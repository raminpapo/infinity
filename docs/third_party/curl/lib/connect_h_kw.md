# Keywords Index: connect.h

**Source:** `third_party/curl/lib/connect.h`
**Total Keywords:** 248

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](connect_h_docs.md)

### `according`

```

/* generic function that returns how much time there is left to run, according
   to the timeouts set */
```

[↑ Back to docs](connect_h_docs.md)

### `addr`

```
#include "nonblock.h" /* for curlx_nonblock(), formerly Curl_nonblock() */
#include "sockaddr.h"
#include "timeval.h"
```

[↑ Back to docs](connect_h_docs.md)

### `address`

```
 * Create a cfilter for making an "ip" connection to the
 * given address, using parameters from `conn`. The "ip" connection
 * can be a TCP socket, a...
```

[↑ Back to docs](connect_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](connect_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](connect_h_docs.md)

### `argument`

```
 * Curl_conncontrol() marks the end of a connection/stream. The 'closeit'
 * argument specifies if it is the end of a connection or a stream.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `attempt`

```
 *
 * It MUST use only the supplied `ai` for its connection attempt.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](connect_h_docs.md)


## B

### `based`

```
 *
 * For stream-based protocols (such as HTTP/2), a stream close will not cause
 * a connection close. Other protocols will close the connection for ...
```

[↑ Back to docs](connect_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](connect_h_docs.md)

### `been`

```

/* TRUE iff shutdown has been started */
bool Curl_shutdown_started(struct Curl_easy *data, int sockindex);
```

[↑ Back to docs](connect_h_docs.md)

### `bit`

```
 *
 * It sets the bit.close bit to TRUE (with an explanation for debug builds),
 * when the connection will close.
```

[↑ Back to docs](connect_h_docs.md)

### `blocking`

```
 * Such a filter may be used in "happy eyeball" scenarios, and its
 * `connect` implementation needs to support non-blocking. Once connected,
 * it MA...
```

[↑ Back to docs](connect_h_docs.md)

### `bool`

```
                         struct curltime *nowp,
                         bool duringconnect);

```

[↑ Back to docs](connect_h_docs.md)

### `both`

```
 * For stream-based protocols (such as HTTP/2), a stream close will not cause
 * a connection close. Other protocols will close the connection for bot...
```

[↑ Back to docs](connect_h_docs.md)

### `builds`

```
 *
 * It sets the bit.close bit to TRUE (with an explanation for debug builds),
 * when the connection will close.
```

[↑ Back to docs](connect_h_docs.md)


## C

### `CONNCTRL_CONNECTION`

```
#define CONNCTRL_KEEP 0 /* undo a marked closure */
#define CONNCTRL_CONNECTION 1
#define CONNCTRL_STREAM 2
```

[↑ Back to docs](connect_h_docs.md)

### `CONNCTRL_KEEP`

```

#define CONNCTRL_KEEP 0 /* undo a marked closure */
#define CONNCTRL_CONNECTION 1
```

[↑ Back to docs](connect_h_docs.md)

### `CONNCTRL_STREAM`

```
#define CONNCTRL_CONNECTION 1
#define CONNCTRL_STREAM 2

```

[↑ Back to docs](connect_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](connect_h_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
                      int closeit
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
                      , const char *reason
```

[↑ Back to docs](connect_h_docs.md)

### `CURL_SOCKET_BAD`

```
 *
 * The returned socket will be CURL_SOCKET_BAD in case of failure!
 */
```

[↑ Back to docs](connect_h_docs.md)

### `CURLcode`

```
 */
typedef CURLcode cf_ip_connect_create(struct Curl_cfilter **pcf,
                                      struct Curl_easy *data,
```

[↑ Back to docs](connect_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `Create`

```
/**
 * Create a cfilter for making an "ip" connection to the
 * given address, using parameters from `conn`. The "ip" connection
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_addr2string`

```

bool Curl_addr2string(struct sockaddr *sa, curl_socklen_t salen,
                      char *addr, int *port);
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_addrinfo`

```
                                      struct connectdata *conn,
                                      const struct Curl_addrinfo *ai,
                ...
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_cf_setup_insert_after`

```

CURLcode Curl_cf_setup_insert_after(struct Curl_cfilter *cf_at,
                                    struct Curl_easy *data,
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_cfilter`

```
 */
typedef CURLcode cf_ip_connect_create(struct Curl_cfilter **pcf,
                                      struct Curl_easy *data,
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_cft_happy_eyeballs`

```

extern struct Curl_cftype Curl_cft_happy_eyeballs;
extern struct Curl_cftype Curl_cft_setup;
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_cft_setup`

```
extern struct Curl_cftype Curl_cft_happy_eyeballs;
extern struct Curl_cftype Curl_cft_setup;

```

[↑ Back to docs](connect_h_docs.md)

### `Curl_cftype`

```

extern struct Curl_cftype Curl_cft_happy_eyeballs;
extern struct Curl_cftype Curl_cft_setup;
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_conn_setup`

```
 */
CURLcode Curl_conn_setup(struct Curl_easy *data,
                         struct connectdata *conn,
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_conn_shutdown_timeleft`

```
 * Returns 0 if there is no limit or shutdown has not started. */
timediff_t Curl_conn_shutdown_timeleft(struct connectdata *conn,
                   ...
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_conncontrol`

```
/*
 * Curl_conncontrol() marks the end of a connection/stream. The 'closeit'
 * argument specifies if it is the end of a connection or a stream.
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_debug_set_transport_provider`

```
#ifdef UNITTESTS
void Curl_debug_set_transport_provider(int transport,
                                       cf_ip_connect_create *cf_create);
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_dns_entry`

```

struct Curl_dns_entry;
struct ip_quadruple;
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_easy`

```
   to the timeouts set */
timediff_t Curl_timeleft(struct Curl_easy *data,
                         struct curltime *nowp,
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_getconnectinfo`

```
 */
curl_socket_t Curl_getconnectinfo(struct Curl_easy *data,
                                  struct connectdata **connp);
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_nonblock`

```

#include "nonblock.h" /* for curlx_nonblock(), formerly Curl_nonblock() */
#include "sockaddr.h"
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_persistconninfo`

```

void Curl_persistconninfo(struct Curl_easy *data, struct connectdata *conn,
                          struct ip_quadruple *ip);
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_shutdown_clear`

```

void Curl_shutdown_clear(struct Curl_easy *data, int sockindex);

```

[↑ Back to docs](connect_h_docs.md)

### `Curl_shutdown_start`

```

void Curl_shutdown_start(struct Curl_easy *data, int sockindex,
                         struct curltime *nowp);
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_shutdown_started`

```
/* TRUE iff shutdown has been started */
bool Curl_shutdown_started(struct Curl_easy *data, int sockindex);

```

[↑ Back to docs](connect_h_docs.md)

### `Curl_shutdown_timeleft`

```
 * sockindex. Returns 0 if there is no limit or shutdown has not started. */
timediff_t Curl_shutdown_timeleft(struct connectdata *conn, int sockindex...
```

[↑ Back to docs](connect_h_docs.md)

### `Curl_timeleft`

```
   to the timeouts set */
timediff_t Curl_timeleft(struct Curl_easy *data,
                         struct curltime *nowp,
```

[↑ Back to docs](connect_h_docs.md)

### `can`

```
 * given address, using parameters from `conn`. The "ip" connection
 * can be a TCP socket, a UDP socket or even a QUIC connection.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `case`

```
 *
 * The returned socket will be CURL_SOCKET_BAD in case of failure!
 */
```

[↑ Back to docs](connect_h_docs.md)

### `cases`

```
 * a connection close. Other protocols will close the connection for both
 * cases.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `cause`

```
 *
 * For stream-based protocols (such as HTTP/2), a stream close will not cause
 * a connection close. Other protocols will close the connection for ...
```

[↑ Back to docs](connect_h_docs.md)

### `cf_at`

```

CURLcode Curl_cf_setup_insert_after(struct Curl_cfilter *cf_at,
                                    struct Curl_easy *data,
```

[↑ Back to docs](connect_h_docs.md)

### `cf_create`

```
void Curl_debug_set_transport_provider(int transport,
                                       cf_ip_connect_create *cf_create);
#endif
```

[↑ Back to docs](connect_h_docs.md)

### `cf_ip_connect_create`

```
 */
typedef CURLcode cf_ip_connect_create(struct Curl_cfilter **pcf,
                                      struct Curl_easy *data,
```

[↑ Back to docs](connect_h_docs.md)

### `cfilter`

```
/**
 * Create a cfilter for making an "ip" connection to the
 * given address, using parameters from `conn`. The "ip" connection
```

[↑ Back to docs](connect_h_docs.md)

### `cfilters`

```
/**
 * Setup the cfilters at `sockindex` in connection `conn`.
 * If no filter chain is installed yet, inspects the configuration
```

[↑ Back to docs](connect_h_docs.md)

### `chain`

```
 * `connect` implementation needs to support non-blocking. Once connected,
 * it MAY be installed in the connection filter chain to serve transfers.
 ...
```

[↑ Back to docs](connect_h_docs.md)

### `char`

```
bool Curl_addr2string(struct sockaddr *sa, curl_socklen_t salen,
                      char *addr, int *port);

```

[↑ Back to docs](connect_h_docs.md)

### `close`

```
/*
 * Curl_conncontrol() marks the end of a connection/stream. The 'closeit'
 * argument specifies if it is the end of a connection or a stream.
```

[↑ Back to docs](connect_h_docs.md)

### `closeit`

```
/*
 * Curl_conncontrol() marks the end of a connection/stream. The 'closeit'
 * argument specifies if it is the end of a connection or a stream.
```

[↑ Back to docs](connect_h_docs.md)

### `closure`

```

#define CONNCTRL_KEEP 0 /* undo a marked closure */
#define CONNCTRL_CONNECTION 1
```

[↑ Back to docs](connect_h_docs.md)

### `configuration`

```
 * Setup the cfilters at `sockindex` in connection `conn`.
 * If no filter chain is installed yet, inspects the configuration
 * in `data` and `conn? ...
```

[↑ Back to docs](connect_h_docs.md)

### `conn`

```
                         struct curltime *nowp,
                         bool duringconnect);

```

[↑ Back to docs](connect_h_docs.md)

### `connclose`

```
#define streamclose(x,y) Curl_conncontrol(x, CONNCTRL_STREAM, y)
#define connclose(x,y) Curl_conncontrol(x, CONNCTRL_CONNECTION, y)
#define connkeep(x...
```

[↑ Back to docs](connect_h_docs.md)

### `connect`

```
                         struct curltime *nowp,
                         bool duringconnect);

```

[↑ Back to docs](connect_h_docs.md)

### `connectdata`

```
 * sockindex. Returns 0 if there is no limit or shutdown has not started. */
timediff_t Curl_shutdown_timeleft(struct connectdata *conn, int sockindex...
```

[↑ Back to docs](connect_h_docs.md)

### `connected`

```
 * Such a filter may be used in "happy eyeball" scenarios, and its
 * `connect` implementation needs to support non-blocking. Once connected,
 * it MA...
```

[↑ Back to docs](connect_h_docs.md)

### `connection`

```

/* return how much time there is left to shutdown the connection at
 * sockindex. Returns 0 if there is no limit or shutdown has not started. */
```

[↑ Back to docs](connect_h_docs.md)

### `connkeep`

```
#define connclose(x,y) Curl_conncontrol(x, CONNCTRL_CONNECTION, y)
#define connkeep(x,y) Curl_conncontrol(x, CONNCTRL_KEEP, y)
#else /* if !DEBUGBUILD...
```

[↑ Back to docs](connect_h_docs.md)

### `connp`

```
curl_socket_t Curl_getconnectinfo(struct Curl_easy *data,
                                  struct connectdata **connp);

```

[↑ Back to docs](connect_h_docs.md)

### `const`

```
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
                      , const char *reason
#endif
```

[↑ Back to docs](connect_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](connect_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](connect_h_docs.md)

### `curl_socket_t`

```
 */
curl_socket_t Curl_getconnectinfo(struct Curl_easy *data,
                                  struct connectdata **connp);
```

[↑ Back to docs](connect_h_docs.md)

### `curl_socklen_t`

```

bool Curl_addr2string(struct sockaddr *sa, curl_socklen_t salen,
                      char *addr, int *port);
```

[↑ Back to docs](connect_h_docs.md)

### `curltime`

```
timediff_t Curl_timeleft(struct Curl_easy *data,
                         struct curltime *nowp,
                         bool duringconnect);
```

[↑ Back to docs](connect_h_docs.md)

### `curlx_nonblock`

```

#include "nonblock.h" /* for curlx_nonblock(), formerly Curl_nonblock() */
#include "sockaddr.h"
```

[↑ Back to docs](connect_h_docs.md)


## D

### `DEBUGBUILD`

```
                      int closeit
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
                      , const char *reason
```

[↑ Back to docs](connect_h_docs.md)

### `DEFAULT_CONNECT_TIMEOUT`

```

#define DEFAULT_CONNECT_TIMEOUT 300000 /* milliseconds == five minutes */

```

[↑ Back to docs](connect_h_docs.md)

### `DEFAULT_SHUTDOWN_TIMEOUT_MS`

```

#define DEFAULT_SHUTDOWN_TIMEOUT_MS   (2 * 1000)

```

[↑ Back to docs](connect_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `data`

```
   to the timeouts set */
timediff_t Curl_timeleft(struct Curl_easy *data,
                         struct curltime *nowp,
```

[↑ Back to docs](connect_h_docs.md)

### `debug`

```
 *
 * It sets the bit.close bit to TRUE (with an explanation for debug builds),
 * when the connection will close.
```

[↑ Back to docs](connect_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_CONNECT_H
#define HEADER_CURL_CONNECT_H
/***************************************************************************
```

[↑ Back to docs](connect_h_docs.md)

### `defined`

```
                      int closeit
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
                      , const char *reason
```

[↑ Back to docs](connect_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](connect_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](connect_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](connect_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](connect_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `duringconnect`

```
                         struct curltime *nowp,
                         bool duringconnect);

```

[↑ Back to docs](connect_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `else`

```
#define connkeep(x,y) Curl_conncontrol(x, CONNCTRL_KEEP, y)
#else /* if !DEBUGBUILD || CURL_DISABLE_VERBOSE_STRINGS */
#define streamclose(x,y) Curl_c...
```

[↑ Back to docs](connect_h_docs.md)

### `end`

```
/*
 * Curl_conncontrol() marks the end of a connection/stream. The 'closeit'
 * argument specifies if it is the end of a connection or a stream.
```

[↑ Back to docs](connect_h_docs.md)

### `endif`

```
                      , const char *reason
#endif
  );
```

[↑ Back to docs](connect_h_docs.md)

### `even`

```
 * given address, using parameters from `conn`. The "ip" connection
 * can be a TCP socket, a UDP socket or even a QUIC connection.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `explanation`

```
 *
 * It sets the bit.close bit to TRUE (with an explanation for debug builds),
 * when the connection will close.
```

[↑ Back to docs](connect_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `extern`

```

extern struct Curl_cftype Curl_cft_happy_eyeballs;
extern struct Curl_cftype Curl_cft_setup;
```

[↑ Back to docs](connect_h_docs.md)

### `extract`

```
/*
 * Used to extract socket and connectdata struct for the most recent
 * transfer on the given Curl_easy.
```

[↑ Back to docs](connect_h_docs.md)

### `eyeball`

```
 *
 * Such a filter may be used in "happy eyeball" scenarios, and its
 * `connect` implementation needs to support non-blocking. Once connected,
```

[↑ Back to docs](connect_h_docs.md)


## F

### `For`

```
 *
 * For stream-based protocols (such as HTTP/2), a stream close will not cause
 * a connection close. Other protocols will close the connection for ...
```

[↑ Back to docs](connect_h_docs.md)

### `failure`

```
 *
 * The returned socket will be CURL_SOCKET_BAD in case of failure!
 */
```

[↑ Back to docs](connect_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](connect_h_docs.md)

### `filter`

```
/**
 * Create a cfilter for making an "ip" connection to the
 * given address, using parameters from `conn`. The "ip" connection
```

[↑ Back to docs](connect_h_docs.md)

### `five`

```

#define DEFAULT_CONNECT_TIMEOUT 300000 /* milliseconds == five minutes */

```

[↑ Back to docs](connect_h_docs.md)

### `for`

```

#include "nonblock.h" /* for curlx_nonblock(), formerly Curl_nonblock() */
#include "sockaddr.h"
```

[↑ Back to docs](connect_h_docs.md)

### `formerly`

```

#include "nonblock.h" /* for curlx_nonblock(), formerly Curl_nonblock() */
#include "sockaddr.h"
```

[↑ Back to docs](connect_h_docs.md)

### `from`

```
 * Create a cfilter for making an "ip" connection to the
 * given address, using parameters from `conn`. The "ip" connection
 * can be a TCP socket, a...
```

[↑ Back to docs](connect_h_docs.md)

### `function`

```

/* generic function that returns how much time there is left to run, according
   to the timeouts set */
```

[↑ Back to docs](connect_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](connect_h_docs.md)


## G

### `generic`

```

/* generic function that returns how much time there is left to run, according
   to the timeouts set */
```

[↑ Back to docs](connect_h_docs.md)

### `given`

```
 * Used to extract socket and connectdata struct for the most recent
 * transfer on the given Curl_easy.
 *
```

[↑ Back to docs](connect_h_docs.md)


## H

### `HEADER_CURL_CONNECT_H`

```
#ifndef HEADER_CURL_CONNECT_H
#define HEADER_CURL_CONNECT_H
```

[↑ Back to docs](connect_h_docs.md)

### `HTTP`

```
 *
 * For stream-based protocols (such as HTTP/2), a stream close will not cause
 * a connection close. Other protocols will close the connection for ...
```

[↑ Back to docs](connect_h_docs.md)

### `happy`

```
 *
 * Such a filter may be used in "happy eyeball" scenarios, and its
 * `connect` implementation needs to support non-blocking. Once connected,
```

[↑ Back to docs](connect_h_docs.md)

### `has`

```
/* return how much time there is left to shutdown the connection at
 * sockindex. Returns 0 if there is no limit or shutdown has not started. */
timed...
```

[↑ Back to docs](connect_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](connect_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `how`

```

/* generic function that returns how much time there is left to run, according
   to the timeouts set */
```

[↑ Back to docs](connect_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](connect_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](connect_h_docs.md)

### `ifdef`

```

#ifdef UNITTESTS
void Curl_debug_set_transport_provider(int transport,
```

[↑ Back to docs](connect_h_docs.md)

### `iff`

```
   to the timeouts set */
timediff_t Curl_timeleft(struct Curl_easy *data,
                         struct curltime *nowp,
```

[↑ Back to docs](connect_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_CONNECT_H
#define HEADER_CURL_CONNECT_H
```

[↑ Back to docs](connect_h_docs.md)

### `implementation`

```
 * Such a filter may be used in "happy eyeball" scenarios, and its
 * `connect` implementation needs to support non-blocking. Once connected,
 * it MA...
```

[↑ Back to docs](connect_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](connect_h_docs.md)

### `inspects`

```
 * Setup the cfilters at `sockindex` in connection `conn`.
 * If no filter chain is installed yet, inspects the configuration
 * in `data` and `conn? ...
```

[↑ Back to docs](connect_h_docs.md)

### `install`

```
 * `connect` implementation needs to support non-blocking. Once connected,
 * it MAY be installed in the connection filter chain to serve transfers.
 ...
```

[↑ Back to docs](connect_h_docs.md)

### `installed`

```
 * `connect` implementation needs to support non-blocking. Once connected,
 * it MAY be installed in the connection filter chain to serve transfers.
 ...
```

[↑ Back to docs](connect_h_docs.md)

### `int`

```

void Curl_shutdown_start(struct Curl_easy *data, int sockindex,
                         struct curltime *nowp);
```

[↑ Back to docs](connect_h_docs.md)

### `ip_quadruple`

```
struct Curl_dns_entry;
struct ip_quadruple;

```

[↑ Back to docs](connect_h_docs.md)

### `its`

```
 *
 * It MUST use only the supplied `ai` for its connection attempt.
 *
```

[↑ Back to docs](connect_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](connect_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](connect_h_docs.md)

### `left`

```

/* generic function that returns how much time there is left to run, according
   to the timeouts set */
```

[↑ Back to docs](connect_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](connect_h_docs.md)

### `limit`

```
/* return how much time there is left to shutdown the connection at
 * sockindex. Returns 0 if there is no limit or shutdown has not started. */
timed...
```

[↑ Back to docs](connect_h_docs.md)


## M

### `MAY`

```
 * `connect` implementation needs to support non-blocking. Once connected,
 * it MAY be installed in the connection filter chain to serve transfers.
 ...
```

[↑ Back to docs](connect_h_docs.md)

### `MUST`

```
 *
 * It MUST use only the supplied `ai` for its connection attempt.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `making`

```
/**
 * Create a cfilter for making an "ip" connection to the
 * given address, using parameters from `conn`. The "ip" connection
```

[↑ Back to docs](connect_h_docs.md)

### `marked`

```

#define CONNCTRL_KEEP 0 /* undo a marked closure */
#define CONNCTRL_CONNECTION 1
```

[↑ Back to docs](connect_h_docs.md)

### `marks`

```
/*
 * Curl_conncontrol() marks the end of a connection/stream. The 'closeit'
 * argument specifies if it is the end of a connection or a stream.
```

[↑ Back to docs](connect_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](connect_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](connect_h_docs.md)

### `milliseconds`

```

#define DEFAULT_CONNECT_TIMEOUT 300000 /* milliseconds == five minutes */

```

[↑ Back to docs](connect_h_docs.md)

### `minutes`

```

#define DEFAULT_CONNECT_TIMEOUT 300000 /* milliseconds == five minutes */

```

[↑ Back to docs](connect_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](connect_h_docs.md)

### `most`

```
/*
 * Used to extract socket and connectdata struct for the most recent
 * transfer on the given Curl_easy.
```

[↑ Back to docs](connect_h_docs.md)

### `much`

```

/* generic function that returns how much time there is left to run, according
   to the timeouts set */
```

[↑ Back to docs](connect_h_docs.md)


## N

### `needs`

```
 * Such a filter may be used in "happy eyeball" scenarios, and its
 * `connect` implementation needs to support non-blocking. Once connected,
 * it MA...
```

[↑ Back to docs](connect_h_docs.md)

### `non`

```

#include "nonblock.h" /* for curlx_nonblock(), formerly Curl_nonblock() */
#include "sockaddr.h"
```

[↑ Back to docs](connect_h_docs.md)

### `nonblock`

```

#include "nonblock.h" /* for curlx_nonblock(), formerly Curl_nonblock() */
#include "sockaddr.h"
```

[↑ Back to docs](connect_h_docs.md)

### `not`

```
/* return how much time there is left to shutdown the connection at
 * sockindex. Returns 0 if there is no limit or shutdown has not started. */
timed...
```

[↑ Back to docs](connect_h_docs.md)

### `nowp`

```
timediff_t Curl_timeleft(struct Curl_easy *data,
                         struct curltime *nowp,
                         bool duringconnect);
```

[↑ Back to docs](connect_h_docs.md)


## O

### `Once`

```
 * Such a filter may be used in "happy eyeball" scenarios, and its
 * `connect` implementation needs to support non-blocking. Once connected,
 * it MA...
```

[↑ Back to docs](connect_h_docs.md)

### `Other`

```
 * For stream-based protocols (such as HTTP/2), a stream close will not cause
 * a connection close. Other protocols will close the connection for bot...
```

[↑ Back to docs](connect_h_docs.md)

### `only`

```
 *
 * It MUST use only the supplied `ai` for its connection attempt.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](connect_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](connect_h_docs.md)

### `parameters`

```
 * Create a cfilter for making an "ip" connection to the
 * given address, using parameters from `conn`. The "ip" connection
 * can be a TCP socket, a...
```

[↑ Back to docs](connect_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](connect_h_docs.md)

### `pcf`

```
 */
typedef CURLcode cf_ip_connect_create(struct Curl_cfilter **pcf,
                                      struct Curl_easy *data,
```

[↑ Back to docs](connect_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](connect_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](connect_h_docs.md)

### `port`

```
bool Curl_addr2string(struct sockaddr *sa, curl_socklen_t salen,
                      char *addr, int *port);

```

[↑ Back to docs](connect_h_docs.md)

### `protocols`

```
 *
 * For stream-based protocols (such as HTTP/2), a stream close will not cause
 * a connection close. Other protocols will close the connection for ...
```

[↑ Back to docs](connect_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](connect_h_docs.md)


## Q

### `QUIC`

```
 * given address, using parameters from `conn`. The "ip" connection
 * can be a TCP socket, a UDP socket or even a QUIC connection.
 *
```

[↑ Back to docs](connect_h_docs.md)


## R

### `Returns`

```
/* return how much time there is left to shutdown the connection at
 * sockindex. Returns 0 if there is no limit or shutdown has not started. */
timed...
```

[↑ Back to docs](connect_h_docs.md)

### `reason`

```
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
                      , const char *reason
#endif
```

[↑ Back to docs](connect_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](connect_h_docs.md)

### `recent`

```
/*
 * Used to extract socket and connectdata struct for the most recent
 * transfer on the given Curl_easy.
```

[↑ Back to docs](connect_h_docs.md)

### `remotehost`

```
                                    struct Curl_easy *data,
                                    const struct Curl_dns_entry *remotehost,
             ...
```

[↑ Back to docs](connect_h_docs.md)

### `return`

```

/* generic function that returns how much time there is left to run, according
   to the timeouts set */
```

[↑ Back to docs](connect_h_docs.md)

### `returned`

```
 *
 * The returned socket will be CURL_SOCKET_BAD in case of failure!
 */
```

[↑ Back to docs](connect_h_docs.md)

### `returns`

```

/* generic function that returns how much time there is left to run, according
   to the timeouts set */
```

[↑ Back to docs](connect_h_docs.md)

### `run`

```

/* generic function that returns how much time there is left to run, according
   to the timeouts set */
```

[↑ Back to docs](connect_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](connect_h_docs.md)

### `Setup`

```
/**
 * Setup the cfilters at `sockindex` in connection `conn`.
 * If no filter chain is installed yet, inspects the configuration
```

[↑ Back to docs](connect_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](connect_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `Such`

```
 *
 * Such a filter may be used in "happy eyeball" scenarios, and its
 * `connect` implementation needs to support non-blocking. Once connected,
```

[↑ Back to docs](connect_h_docs.md)

### `salen`

```

bool Curl_addr2string(struct sockaddr *sa, curl_socklen_t salen,
                      char *addr, int *port);
```

[↑ Back to docs](connect_h_docs.md)

### `scenarios`

```
 *
 * Such a filter may be used in "happy eyeball" scenarios, and its
 * `connect` implementation needs to support non-blocking. Once connected,
```

[↑ Back to docs](connect_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](connect_h_docs.md)

### `serve`

```
 * `connect` implementation needs to support non-blocking. Once connected,
 * it MAY be installed in the connection filter chain to serve transfers.
 ...
```

[↑ Back to docs](connect_h_docs.md)

### `set`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](connect_h_docs.md)

### `sets`

```
 *
 * It sets the bit.close bit to TRUE (with an explanation for debug builds),
 * when the connection will close.
```

[↑ Back to docs](connect_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](connect_h_docs.md)

### `shutdown`

```

void Curl_shutdown_start(struct Curl_easy *data, int sockindex,
                         struct curltime *nowp);
```

[↑ Back to docs](connect_h_docs.md)

### `sockaddr`

```
#include "nonblock.h" /* for curlx_nonblock(), formerly Curl_nonblock() */
#include "sockaddr.h"
#include "timeval.h"
```

[↑ Back to docs](connect_h_docs.md)

### `socket`

```
/*
 * Used to extract socket and connectdata struct for the most recent
 * transfer on the given Curl_easy.
```

[↑ Back to docs](connect_h_docs.md)

### `sockindex`

```

void Curl_shutdown_start(struct Curl_easy *data, int sockindex,
                         struct curltime *nowp);
```

[↑ Back to docs](connect_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](connect_h_docs.md)

### `specifies`

```
 * Curl_conncontrol() marks the end of a connection/stream. The 'closeit'
 * argument specifies if it is the end of a connection or a stream.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `ssl_mode`

```
                                    int transport,
                                    int ssl_mode);

```

[↑ Back to docs](connect_h_docs.md)

### `started`

```
/* return how much time there is left to shutdown the connection at
 * sockindex. Returns 0 if there is no limit or shutdown has not started. */
timed...
```

[↑ Back to docs](connect_h_docs.md)

### `stream`

```
/*
 * Curl_conncontrol() marks the end of a connection/stream. The 'closeit'
 * argument specifies if it is the end of a connection or a stream.
```

[↑ Back to docs](connect_h_docs.md)

### `streamclose`

```
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
#define streamclose(x,y) Curl_conncontrol(x, CONNCTRL_STREAM, y)
#define connclose(x...
```

[↑ Back to docs](connect_h_docs.md)

### `struct`

```

struct Curl_dns_entry;
struct ip_quadruple;
```

[↑ Back to docs](connect_h_docs.md)

### `such`

```
 *
 * For stream-based protocols (such as HTTP/2), a stream close will not cause
 * a connection close. Other protocols will close the connection for ...
```

[↑ Back to docs](connect_h_docs.md)

### `suitable`

```
 * If no filter chain is installed yet, inspects the configuration
 * in `data` and `conn? to install a suitable filter chain.
 */
```

[↑ Back to docs](connect_h_docs.md)

### `supplied`

```
 *
 * It MUST use only the supplied `ai` for its connection attempt.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `support`

```
 * Such a filter may be used in "happy eyeball" scenarios, and its
 * `connect` implementation needs to support non-blocking. Once connected,
 * it MA...
```

[↑ Back to docs](connect_h_docs.md)


## T

### `TCP`

```
 * given address, using parameters from `conn`. The "ip" connection
 * can be a TCP socket, a UDP socket or even a QUIC connection.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `TRUE`

```

/* TRUE iff shutdown has been started */
bool Curl_shutdown_started(struct Curl_easy *data, int sockindex);
```

[↑ Back to docs](connect_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](connect_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](connect_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](connect_h_docs.md)

### `that`

```

/* generic function that returns how much time there is left to run, according
   to the timeouts set */
```

[↑ Back to docs](connect_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](connect_h_docs.md)

### `there`

```

/* generic function that returns how much time there is left to run, according
   to the timeouts set */
```

[↑ Back to docs](connect_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](connect_h_docs.md)

### `time`

```
#include "sockaddr.h"
#include "timeval.h"

```

[↑ Back to docs](connect_h_docs.md)

### `timediff_t`

```
   to the timeouts set */
timediff_t Curl_timeleft(struct Curl_easy *data,
                         struct curltime *nowp,
```

[↑ Back to docs](connect_h_docs.md)

### `timeouts`

```
/* generic function that returns how much time there is left to run, according
   to the timeouts set */
timediff_t Curl_timeleft(struct Curl_easy *da...
```

[↑ Back to docs](connect_h_docs.md)

### `timeval`

```
#include "sockaddr.h"
#include "timeval.h"

```

[↑ Back to docs](connect_h_docs.md)

### `transfer`

```
 * Used to extract socket and connectdata struct for the most recent
 * transfer on the given Curl_easy.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `transfers`

```
 * `connect` implementation needs to support non-blocking. Once connected,
 * it MAY be installed in the connection filter chain to serve transfers.
 ...
```

[↑ Back to docs](connect_h_docs.md)

### `transport`

```
                                      const struct Curl_addrinfo *ai,
                                      int transport);

```

[↑ Back to docs](connect_h_docs.md)

### `typedef`

```
 */
typedef CURLcode cf_ip_connect_create(struct Curl_cfilter **pcf,
                                      struct Curl_easy *data,
```

[↑ Back to docs](connect_h_docs.md)


## U

### `UDP`

```
 * given address, using parameters from `conn`. The "ip" connection
 * can be a TCP socket, a UDP socket or even a QUIC connection.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `UNITTESTS`

```

#ifdef UNITTESTS
void Curl_debug_set_transport_provider(int transport,
```

[↑ Back to docs](connect_h_docs.md)

### `Used`

```
/*
 * Used to extract socket and connectdata struct for the most recent
 * transfer on the given Curl_easy.
```

[↑ Back to docs](connect_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](connect_h_docs.md)

### `undo`

```

#define CONNCTRL_KEEP 0 /* undo a marked closure */
#define CONNCTRL_CONNECTION 1
```

[↑ Back to docs](connect_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](connect_h_docs.md)

### `used`

```
 *
 * Such a filter may be used in "happy eyeball" scenarios, and its
 * `connect` implementation needs to support non-blocking. Once connected,
```

[↑ Back to docs](connect_h_docs.md)

### `using`

```
 * Create a cfilter for making an "ip" connection to the
 * given address, using parameters from `conn`. The "ip" connection
 * can be a TCP socket, a...
```

[↑ Back to docs](connect_h_docs.md)


## V

### `void`

```

void Curl_shutdown_start(struct Curl_easy *data, int sockindex,
                         struct curltime *nowp);
```

[↑ Back to docs](connect_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](connect_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](connect_h_docs.md)

### `when`

```
 * It sets the bit.close bit to TRUE (with an explanation for debug builds),
 * when the connection will close.
 */
```

[↑ Back to docs](connect_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](connect_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](connect_h_docs.md)

### `will`

```
 *
 * The returned socket will be CURL_SOCKET_BAD in case of failure!
 */
```

[↑ Back to docs](connect_h_docs.md)

### `with`

```
 *
 * It sets the bit.close bit to TRUE (with an explanation for debug builds),
 * when the connection will close.
```

[↑ Back to docs](connect_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](connect_h_docs.md)

### `yet`

```
 * Setup the cfilters at `sockindex` in connection `conn`.
 * If no filter chain is installed yet, inspects the configuration
 * in `data` and `conn? ...
```

[↑ Back to docs](connect_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](connect_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
