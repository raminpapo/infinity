# Keywords Index: hostip.h

**Source:** `third_party/curl/lib/hostip.h`
**Total Keywords:** 365

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip_h_docs.md)

### `API`

```
/*
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for diffe...
```

[↑ Back to docs](hostip_h_docs.md)

### `Allocate`

```

/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
```

[↑ Back to docs](hostip_h_docs.md)

### `according`

```
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
 * required for storing all possible aliases and IP numbers is according to
 *...
```

[↑ Back to docs](hostip_h_docs.md)

### `addr`

```
#include "hash.h"
#include "curl_addrinfo.h"
#include "timeval.h" /* for timediff_t */
```

[↑ Back to docs](hostip_h_docs.md)

### `address`

```
/*
 * Curl_printable_address() returns a printable version of the 1st address
 * given in the 'ip' argument. The result will be stored in the buf that...
```

[↑ Back to docs](hostip_h_docs.md)

### `addrinfo`

```
#include "hash.h"
#include "curl_addrinfo.h"
#include "timeval.h" /* for timediff_t */
```

[↑ Back to docs](hostip_h_docs.md)

### `after`

```
 *
 * The returned data *MUST* be "unlocked" with Curl_resolv_unlock() after
 * use, or we will leak memory!
```

[↑ Back to docs](hostip_h_docs.md)

### `aliases`

```
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
 * required for storing all possible aliases and IP numbers is according to
 *...
```

[↑ Back to docs](hostip_h_docs.md)

### `all`

```
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
 * required for storing all possible aliases and IP numbers is according to
 *...
```

[↑ Back to docs](hostip_h_docs.md)

### `allow`

```

#define CURL_TIMEOUT_RESOLVE 300 /* when using asynch methods, we allow this
                                    many seconds for a name resolve */
```

[↑ Back to docs](hostip_h_docs.md)

### `alpns`

```
  char *target;
  char *alpns; /* keytag = 1 */
  bool no_def_alpn; /* keytag = 2 */
```

[↑ Back to docs](hostip_h_docs.md)

### `already`

```
/*
 * Curl_fetch_addr() fetches a 'Curl_dns_entry' already in the DNS cache.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip_h_docs.md)

### `any`

```
#define CURL_TIMEOUT_RESOLVE 300 /* when using asynch methods, we allow this
                                    many seconds for a name resolve */

```

[↑ Back to docs](hostip_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip_h_docs.md)

### `argument`

```
 * name resolve layers (selected at build-time). They all take this same set
 * of arguments
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `arguments`

```
 * name resolve layers (selected at build-time). They all take this same set
 * of arguments
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `asyn`

```
#include "timeval.h" /* for timediff_t */
#include "asyn.h"

```

[↑ Back to docs](hostip_h_docs.md)

### `async`

```

#define CURL_TIMEOUT_RESOLVE 300 /* when using asynch methods, we allow this
                                    many seconds for a name resolve */
```

[↑ Back to docs](hostip_h_docs.md)

### `asynch`

```

#define CURL_TIMEOUT_RESOLVE 300 /* when using asynch methods, we allow this
                                    many seconds for a name resolve */
```

[↑ Back to docs](hostip_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_h_docs.md)


## B

### `backend`

```
/*
 * Function provided by the resolver backend to set DNS servers to use.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `badness`

```
 * Curl_global_host_cache_init() initializes and sets up a global DNS cache.
 * Global DNS cache is general badness. Do not use. This will be removed ...
```

[↑ Back to docs](hostip_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip_h_docs.md)

### `been`

```
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `big`

```
 * given in the 'ip' argument. The result will be stored in the buf that is
 * bufsize bytes big.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `bool`

```
  char *alpns; /* keytag = 1 */
  bool no_def_alpn; /* keytag = 2 */
  /*
```

[↑ Back to docs](hostip_h_docs.md)

### `buf`

```
/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
 * req...
```

[↑ Back to docs](hostip_h_docs.md)

### `buffer`

```
/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
 * req...
```

[↑ Back to docs](hostip_h_docs.md)

### `bufsize`

```
 * given in the 'ip' argument. The result will be stored in the buf that is
 * bufsize bytes big.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `build`

```
 * source file. There are several versions of this function - for different
 * name resolve layers (selected at build-time). They all take this same s...
```

[↑ Back to docs](hostip_h_docs.md)

### `builds`

```

/* IPv4 threadsafe resolve function used for synch and asynch builds */
struct Curl_addrinfo *Curl_ipv4_resolve_r(const char *hostname, int port);
```

[↑ Back to docs](hostip_h_docs.md)

### `bytes`

```
/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
 * req...
```

[↑ Back to docs](hostip_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip_h_docs.md)

### `CURLE_OK`

```

#define CURL_ASYNC_SUCCESS CURLE_OK

```

[↑ Back to docs](hostip_h_docs.md)

### `CURLOPT_RESOLVE`

```
#endif
  /* timestamp == 0 -- permanent CURLOPT_RESOLVE entry (does not time out) */
  time_t timestamp;
```

[↑ Back to docs](hostip_h_docs.md)

### `CURLRESOLV_ERROR`

```
  CURLRESOLV_TIMEDOUT = -2,
  CURLRESOLV_ERROR    = -1,
  CURLRESOLV_RESOLVED =  0,
```

[↑ Back to docs](hostip_h_docs.md)

### `CURLRESOLV_PENDING`

```
  CURLRESOLV_RESOLVED =  0,
  CURLRESOLV_PENDING  =  1
};
```

[↑ Back to docs](hostip_h_docs.md)

### `CURLRESOLV_RESOLVED`

```
  CURLRESOLV_ERROR    = -1,
  CURLRESOLV_RESOLVED =  0,
  CURLRESOLV_PENDING  =  1
```

[↑ Back to docs](hostip_h_docs.md)

### `CURLRESOLV_TIMEDOUT`

```
enum resolve_t {
  CURLRESOLV_TIMEDOUT = -2,
  CURLRESOLV_ERROR    = -1,
```

[↑ Back to docs](hostip_h_docs.md)

### `CURL_ASYNC_SUCCESS`

```

#define CURL_ASYNC_SUCCESS CURLE_OK

```

[↑ Back to docs](hostip_h_docs.md)

### `CURL_HOSTENT_SIZE`

```
 */
#define CURL_HOSTENT_SIZE 9000

```

[↑ Back to docs](hostip_h_docs.md)

### `CURL_INADDR_NONE`

```
#ifndef INADDR_NONE
#define CURL_INADDR_NONE (in_addr_t) ~0
#else
```

[↑ Back to docs](hostip_h_docs.md)

### `CURL_IPRESOLVE_`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip_h_docs.md)

### `CURL_MAXLEN_host_name`

```

#define CURL_MAXLEN_host_name 253

```

[↑ Back to docs](hostip_h_docs.md)

### `CURL_TIMEOUT_RESOLVE`

```

#define CURL_TIMEOUT_RESOLVE 300 /* when using asynch methods, we allow this
                                    many seconds for a name resolve */
```

[↑ Back to docs](hostip_h_docs.md)

### `CURLcode`

```

CURLcode Curl_once_resolved(struct Curl_easy *data, bool *protocol_connect);

```

[↑ Back to docs](hostip_h_docs.md)

### `Clean`

```
/*
 * Clean off entries from the cache
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_addrinfo`

```
struct Curl_dns_entry {
  struct Curl_addrinfo *addr;
#ifdef USE_HTTPSRR
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_addrinfo_callback`

```
/*
 * Curl_addrinfo_callback() is used when we build with any asynch specialty.
 * Handles end of async request processing. Inserts ai into hostcache ...
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_cache_addr`

```
/*
 * Curl_cache_addr() stores a 'Curl_addrinfo' struct in the DNS cache.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_dns_entry`

```

struct Curl_dns_entry {
  struct Curl_addrinfo *addr;
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_easy`

```
struct hostent;
struct Curl_easy;
struct connectdata;
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_fetch_addr`

```
/*
 * Curl_fetch_addr() fetches a 'Curl_dns_entry' already in the DNS cache.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_getaddrinfo`

```
/*
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for diffe...
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_global_host_cache_init`

```
/*
 * Curl_global_host_cache_init() initializes and sets up a global DNS cache.
 * Global DNS cache is general badness. Do not use. This will be remov...
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_hash`

```
 *
 * Returns a struct Curl_hash pointer on success, NULL on failure.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_host_is_ipnum`

```

bool Curl_host_is_ipnum(const char *hostname);

```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_hostcache_clean`

```
 */
void Curl_hostcache_clean(struct Curl_easy *data, struct Curl_hash *hash);

```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_hostcache_prune`

```
/* prune old entries from the DNS cache */
void Curl_hostcache_prune(struct Curl_easy *data);

```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_https_rrinfo`

```

struct Curl_https_rrinfo {
  size_t len; /* raw encoded length */
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_init_dnscache`

```
/* init a new dns cache */
void Curl_init_dnscache(struct Curl_hash *hash, size_t hashsize);

```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_ipv4_resolve_r`

```
/* IPv4 threadsafe resolve function used for synch and asynch builds */
struct Curl_addrinfo *Curl_ipv4_resolve_r(const char *hostname, int port);

```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_ipv6works`

```
/*
 * Curl_ipv6works() returns TRUE if IPv6 seems to work.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_ipvalid`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_loadhostpairs`

```
 */
CURLcode Curl_loadhostpairs(struct Curl_easy *data);
CURLcode Curl_resolv_check(struct Curl_easy *data,
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_once_resolved`

```

CURLcode Curl_once_resolved(struct Curl_easy *data, bool *protocol_connect);

```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_printable_address`

```
/*
 * Curl_printable_address() returns a printable version of the 1st address
 * given in the 'ip' argument. The result will be stored in the buf that...
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_resolv`

```
  time_t timestamp;
  /* use-counter, use Curl_resolv_unlock to release reference */
  long inuse;
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_resolv_check`

```
CURLcode Curl_loadhostpairs(struct Curl_easy *data);
CURLcode Curl_resolv_check(struct Curl_easy *data,
                           struct Curl_dns_ent...
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_resolv_getsock`

```
                           struct Curl_dns_entry **dns);
int Curl_resolv_getsock(struct Curl_easy *data,
                        curl_socket_t *socks)...
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_resolv_timeout`

```
                           struct Curl_dns_entry **dnsentry);
enum resolve_t Curl_resolv_timeout(struct Curl_easy *data,
                             ...
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_resolv_unlock`

```
  time_t timestamp;
  /* use-counter, use Curl_resolv_unlock to release reference */
  long inuse;
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_resolver_error`

```

CURLcode Curl_resolver_error(struct Curl_easy *data);
#endif /* HEADER_CURL_HOSTIP_H */
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_set_dns_interface`

```
 */
CURLcode Curl_set_dns_interface(struct Curl_easy *data,
                                const char *interf);
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_set_dns_local_ip4`

```
 */
CURLcode Curl_set_dns_local_ip4(struct Curl_easy *data,
                                const char *local_ip4);
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_set_dns_local_ip6`

```
 */
CURLcode Curl_set_dns_local_ip6(struct Curl_easy *data,
                                const char *local_ip6);
```

[↑ Back to docs](hostip_h_docs.md)

### `Curl_set_dns_servers`

```
 */
CURLcode Curl_set_dns_servers(struct Curl_easy *data, char *servers);

```

[↑ Back to docs](hostip_h_docs.md)

### `cache`

```
/*
 * Curl_global_host_cache_init() initializes and sets up a global DNS cache.
 * Global DNS cache is general badness. Do not use. This will be remov...
```

[↑ Back to docs](hostip_h_docs.md)

### `char`

```
  size_t len; /* raw encoded length */
  unsigned char *val; /* raw encoded octets */
  /*
```

[↑ Back to docs](hostip_h_docs.md)

### `checks`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip_h_docs.md)

### `codes`

```
 */
/* return codes */
enum resolve_t {
```

[↑ Back to docs](hostip_h_docs.md)

### `completed`

```
 * status is CURL_ASYNC_SUCCESS. Twiddles fields in conn to indicate async
 * request completed whether successful or failed.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `conn`

```
struct Curl_easy;
struct connectdata;

```

[↑ Back to docs](hostip_h_docs.md)

### `connectdata`

```
struct Curl_easy;
struct connectdata;

```

[↑ Back to docs](hostip_h_docs.md)

### `const`

```

bool Curl_host_is_ipnum(const char *hostname);

```

[↑ Back to docs](hostip_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `counter`

```
  time_t timestamp;
  /* use-counter, use Curl_resolv_unlock to release reference */
  long inuse;
```

[↑ Back to docs](hostip_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `curl_addrinfo`

```
#include "hash.h"
#include "curl_addrinfo.h"
#include "timeval.h" /* for timediff_t */
```

[↑ Back to docs](hostip_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include "hash.h"
```

[↑ Back to docs](hostip_h_docs.md)

### `curl_socket_t`

```
int Curl_resolv_getsock(struct Curl_easy *data,
                        curl_socket_t *socks);

```

[↑ Back to docs](hostip_h_docs.md)


## D

### `DNS`

```
/*
 * Curl_global_host_cache_init() initializes and sets up a global DNS cache.
 * Global DNS cache is general badness. Do not use. This will be remov...
```

[↑ Back to docs](hostip_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `data`

```
struct Curl_easy;
struct connectdata;

```

[↑ Back to docs](hostip_h_docs.md)

### `datatracker`

```
   * order of the keytag numbers defined at
   * https://datatracker.ietf.org/doc/html/rfc9460#section-14.3.2
   */
```

[↑ Back to docs](hostip_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_HOSTIP_H
#define HEADER_CURL_HOSTIP_H
/***************************************************************************
```

[↑ Back to docs](hostip_h_docs.md)

### `defined`

```
   * first (priority, target), then the others in the
   * order of the keytag numbers defined at
   * https://datatracker.ietf.org/doc/html/rfc9460#s...
```

[↑ Back to docs](hostip_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip_h_docs.md)

### `different`

```
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for differen...
```

[↑ Back to docs](hostip_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip_h_docs.md)

### `dns`

```

struct Curl_dns_entry {
  struct Curl_addrinfo *addr;
```

[↑ Back to docs](hostip_h_docs.md)

### `dnsentry`

```
                           bool allowDOH,
                           struct Curl_dns_entry **dnsentry);
enum resolve_t Curl_resolv_timeout(struct Curl...
```

[↑ Back to docs](hostip_h_docs.md)

### `doc`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `does`

```
#endif
  /* timestamp == 0 -- permanent CURLOPT_RESOLVE entry (does not time out) */
  time_t timestamp;
```

[↑ Back to docs](hostip_h_docs.md)

### `domain`

```
  int hostport;
  /* hostname that resolved to addr. may be NULL (unix domain sockets). */
  char hostname[1];
```

[↑ Back to docs](hostip_h_docs.md)


## E

### `echconfiglist`

```
  size_t ipv4hints_len;
  unsigned char *echconfiglist; /* keytag = 5 */
  size_t echconfiglist_len;
```

[↑ Back to docs](hostip_h_docs.md)

### `echconfiglist_len`

```
  unsigned char *echconfiglist; /* keytag = 5 */
  size_t echconfiglist_len;
  unsigned char *ipv6hints; /* keytag = 6 */
```

[↑ Back to docs](hostip_h_docs.md)

### `edition`

```
 * required for storing all possible aliases and IP numbers is according to
 * Stevens' Unix Network Programming 2nd edition, p. 304: 8192 bytes!
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `else`

```
bool Curl_ipv6works(struct Curl_easy *data);
#else
#define Curl_ipv6works(x) FALSE
```

[↑ Back to docs](hostip_h_docs.md)

### `encoded`

```
struct Curl_https_rrinfo {
  size_t len; /* raw encoded length */
  unsigned char *val; /* raw encoded octets */
```

[↑ Back to docs](hostip_h_docs.md)

### `end`

```
# include <stdint.h>
#endif

```

[↑ Back to docs](hostip_h_docs.md)

### `endif`

```
# include <stdint.h>
#endif

```

[↑ Back to docs](hostip_h_docs.md)

### `enough`

```

/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
```

[↑ Back to docs](hostip_h_docs.md)

### `entries`

```

/* prune old entries from the DNS cache */
void Curl_hostcache_prune(struct Curl_easy *data);
```

[↑ Back to docs](hostip_h_docs.md)

### `entry`

```

struct Curl_dns_entry {
  struct Curl_addrinfo *addr;
```

[↑ Back to docs](hostip_h_docs.md)

### `enum`

```
/* return codes */
enum resolve_t {
  CURLRESOLV_TIMEDOUT = -2,
```

[↑ Back to docs](hostip_h_docs.md)

### `everything`

```
/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
 * req...
```

[↑ Back to docs](hostip_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip_h_docs.md)


## F

### `FALSE`

```
#else
#define Curl_ipv6works(x) FALSE
#endif
```

[↑ Back to docs](hostip_h_docs.md)

### `Function`

```
/*
 * Function provided by the resolver backend to set DNS servers to use.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `failed`

```
 * status is CURL_ASYNC_SUCCESS. Twiddles fields in conn to indicate async
 * request completed whether successful or failed.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `failure`

```
 *
 * Returns a struct Curl_hash pointer on success, NULL on failure.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `fetches`

```
/*
 * Curl_fetch_addr() fetches a 'Curl_dns_entry' already in the DNS cache.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `fields`

```
  /*
   * fields from HTTPS RR, with the mandatory fields
   * first (priority, target), then the others in the
```

[↑ Back to docs](hostip_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip_h_docs.md)

### `first`

```
   * fields from HTTPS RR, with the mandatory fields
   * first (priority, target), then the others in the
   * order of the keytag numbers defined at
```

[↑ Back to docs](hostip_h_docs.md)

### `for`

```
#include "curl_addrinfo.h"
#include "timeval.h" /* for timediff_t */
#include "asyn.h"
```

[↑ Back to docs](hostip_h_docs.md)

### `from`

```
  /*
   * fields from HTTPS RR, with the mandatory fields
   * first (priority, target), then the others in the
```

[↑ Back to docs](hostip_h_docs.md)

### `full`

```

/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
```

[↑ Back to docs](hostip_h_docs.md)

### `function`

```
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for differen...
```

[↑ Back to docs](hostip_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `future`

```
 * Global DNS cache is general badness. Do not use. This will be removed in
 * a future version. Use the share interface instead!
 *
```

[↑ Back to docs](hostip_h_docs.md)


## G

### `Global`

```
 * Curl_global_host_cache_init() initializes and sets up a global DNS cache.
 * Global DNS cache is general badness. Do not use. This will be removed ...
```

[↑ Back to docs](hostip_h_docs.md)

### `general`

```
 * Curl_global_host_cache_init() initializes and sets up a global DNS cache.
 * Global DNS cache is general badness. Do not use. This will be removed ...
```

[↑ Back to docs](hostip_h_docs.md)

### `generic`

```
/*
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for diffe...
```

[↑ Back to docs](hostip_h_docs.md)

### `given`

```
 * Curl_printable_address() returns a printable version of the 1st address
 * given in the 'ip' argument. The result will be stored in the buf that is...
```

[↑ Back to docs](hostip_h_docs.md)

### `global`

```
/*
 * Curl_global_host_cache_init() initializes and sets up a global DNS cache.
 * Global DNS cache is general badness. Do not use. This will be remov...
```

[↑ Back to docs](hostip_h_docs.md)


## H

### `HEADER_CURL_HOSTIP_H`

```
#ifndef HEADER_CURL_HOSTIP_H
#define HEADER_CURL_HOSTIP_H
```

[↑ Back to docs](hostip_h_docs.md)

### `HTTPS`

```

#ifdef USE_HTTPSRR
# include <stdint.h>
```

[↑ Back to docs](hostip_h_docs.md)

### `Handles`

```
 * Curl_addrinfo_callback() is used when we build with any asynch specialty.
 * Handles end of async request processing. Inserts ai into hostcache whe...
```

[↑ Back to docs](hostip_h_docs.md)

### `hash`

```
#include "curl_setup.h"
#include "hash.h"
#include "curl_addrinfo.h"
```

[↑ Back to docs](hostip_h_docs.md)

### `hashsize`

```
/* init a new dns cache */
void Curl_init_dnscache(struct Curl_hash *hash, size_t hashsize);

```

[↑ Back to docs](hostip_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `hinfo`

```
#ifdef USE_HTTPSRR
  struct Curl_https_rrinfo *hinfo;
#endif
```

[↑ Back to docs](hostip_h_docs.md)

### `hold`

```

/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
```

[↑ Back to docs](hostip_h_docs.md)

### `host`

```
struct addrinfo;
struct hostent;
struct Curl_easy;
```

[↑ Back to docs](hostip_h_docs.md)

### `hostcache`

```
/* prune old entries from the DNS cache */
void Curl_hostcache_prune(struct Curl_easy *data);

```

[↑ Back to docs](hostip_h_docs.md)

### `hostent`

```
struct addrinfo;
struct hostent;
struct Curl_easy;
```

[↑ Back to docs](hostip_h_docs.md)

### `hostlen`

```
Curl_cache_addr(struct Curl_easy *data, struct Curl_addrinfo *addr,
                const char *hostname, size_t hostlen, int port);

```

[↑ Back to docs](hostip_h_docs.md)

### `hostname`

```
  long inuse;
  /* hostname port number that resolved to addr. */
  int hostport;
```

[↑ Back to docs](hostip_h_docs.md)

### `hostport`

```
  /* hostname port number that resolved to addr. */
  int hostport;
  /* hostname that resolved to addr. may be NULL (unix domain sockets). */
```

[↑ Back to docs](hostip_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_h_docs.md)


## I

### `INADDR_NONE`

```

#ifndef INADDR_NONE
#define CURL_INADDR_NONE (in_addr_t) ~0
```

[↑ Back to docs](hostip_h_docs.md)

### `IPv4`

```

/* IPv4 threadsafe resolve function used for synch and asynch builds */
struct Curl_addrinfo *Curl_ipv4_resolve_r(const char *hostname, int port);
```

[↑ Back to docs](hostip_h_docs.md)

### `IPv6`

```
/*
 * Curl_ipv6works() returns TRUE if IPv6 seems to work.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `Inserts`

```
 * Curl_addrinfo_callback() is used when we build with any asynch specialty.
 * Handles end of async request processing. Inserts ai into hostcache whe...
```

[↑ Back to docs](hostip_h_docs.md)

### `ietf`

```
   * order of the keytag numbers defined at
   * https://datatracker.ietf.org/doc/html/rfc9460#section-14.3.2
   */
```

[↑ Back to docs](hostip_h_docs.md)

### `ifdef`

```

#ifdef USE_HTTPSRR
# include <stdint.h>
```

[↑ Back to docs](hostip_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_HOSTIP_H
#define HEADER_CURL_HOSTIP_H
```

[↑ Back to docs](hostip_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `in`

```
#ifndef HEADER_CURL_HOSTIP_H
#define HEADER_CURL_HOSTIP_H
/***************************************************************************
```

[↑ Back to docs](hostip_h_docs.md)

### `in_addr_t`

```
#ifndef INADDR_NONE
#define CURL_INADDR_NONE (in_addr_t) ~0
#else
```

[↑ Back to docs](hostip_h_docs.md)

### `include`

```

#include "curl_setup.h"
#include "hash.h"
```

[↑ Back to docs](hostip_h_docs.md)

### `indicate`

```
 * Handles end of async request processing. Inserts ai into hostcache when
 * status is CURL_ASYNC_SUCCESS. Twiddles fields in conn to indicate async
...
```

[↑ Back to docs](hostip_h_docs.md)

### `info`

```
#include "hash.h"
#include "curl_addrinfo.h"
#include "timeval.h" /* for timediff_t */
```

[↑ Back to docs](hostip_h_docs.md)

### `information`

```

/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
```

[↑ Back to docs](hostip_h_docs.md)

### `init`

```
/*
 * Curl_global_host_cache_init() initializes and sets up a global DNS cache.
 * Global DNS cache is general badness. Do not use. This will be remov...
```

[↑ Back to docs](hostip_h_docs.md)

### `initializes`

```
/*
 * Curl_global_host_cache_init() initializes and sets up a global DNS cache.
 * Global DNS cache is general badness. Do not use. This will be remov...
```

[↑ Back to docs](hostip_h_docs.md)

### `instead`

```
 * Global DNS cache is general badness. Do not use. This will be removed in
 * a future version. Use the share interface instead!
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `int`

```
#ifdef USE_HTTPSRR
# include <stdint.h>
#endif
```

[↑ Back to docs](hostip_h_docs.md)

### `interf`

```
 * Global DNS cache is general badness. Do not use. This will be removed in
 * a future version. Use the share interface instead!
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `interface`

```
 * Global DNS cache is general badness. Do not use. This will be removed in
 * a future version. Use the share interface instead!
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `into`

```
 * Curl_addrinfo_callback() is used when we build with any asynch specialty.
 * Handles end of async request processing. Inserts ai into hostcache whe...
```

[↑ Back to docs](hostip_h_docs.md)

### `inuse`

```
  /* use-counter, use Curl_resolv_unlock to release reference */
  long inuse;
  /* hostname port number that resolved to addr. */
```

[↑ Back to docs](hostip_h_docs.md)

### `ipv4hints`

```
   */
  unsigned char *ipv4hints; /* keytag = 4 */
  size_t ipv4hints_len;
```

[↑ Back to docs](hostip_h_docs.md)

### `ipv4hints_len`

```
  unsigned char *ipv4hints; /* keytag = 4 */
  size_t ipv4hints_len;
  unsigned char *echconfiglist; /* keytag = 5 */
```

[↑ Back to docs](hostip_h_docs.md)

### `ipv6hints`

```
  size_t echconfiglist_len;
  unsigned char *ipv6hints; /* keytag = 6 */
  size_t ipv6hints_len;
```

[↑ Back to docs](hostip_h_docs.md)

### `ipv6hints_len`

```
  unsigned char *ipv6hints; /* keytag = 6 */
  size_t ipv6hints_len;
};
```

[↑ Back to docs](hostip_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `keytag`

```
   * first (priority, target), then the others in the
   * order of the keytag numbers defined at
   * https://datatracker.ietf.org/doc/html/rfc9460#s...
```

[↑ Back to docs](hostip_h_docs.md)

### `known`

```
/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
 * req...
```

[↑ Back to docs](hostip_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `layers`

```
 * source file. There are several versions of this function - for different
 * name resolve layers (selected at build-time). They all take this same s...
```

[↑ Back to docs](hostip_h_docs.md)

### `leak`

```
 * The returned data *MUST* be "unlocked" with Curl_resolv_unlock() after
 * use, or we will leak memory!
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `least`

```
/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
 * req...
```

[↑ Back to docs](hostip_h_docs.md)

### `len`

```
struct Curl_https_rrinfo {
  size_t len; /* raw encoded length */
  unsigned char *val; /* raw encoded octets */
```

[↑ Back to docs](hostip_h_docs.md)

### `length`

```
struct Curl_https_rrinfo {
  size_t len; /* raw encoded length */
  unsigned char *val; /* raw encoded octets */
```

[↑ Back to docs](hostip_h_docs.md)

### `level`

```
/*
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for diffe...
```

[↑ Back to docs](hostip_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip_h_docs.md)

### `local`

```
 * Function provided by the resolver backend to set
 * local IPv4 address to use as source address for DNS requests
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `local_ip4`

```
 */
CURLcode Curl_set_dns_local_ip4(struct Curl_easy *data,
                                const char *local_ip4);
```

[↑ Back to docs](hostip_h_docs.md)

### `local_ip6`

```
 */
CURLcode Curl_set_dns_local_ip6(struct Curl_easy *data,
                                const char *local_ip6);
```

[↑ Back to docs](hostip_h_docs.md)

### `long`

```
  /* use-counter, use Curl_resolv_unlock to release reference */
  long inuse;
  /* hostname port number that resolved to addr. */
```

[↑ Back to docs](hostip_h_docs.md)

### `low`

```

#define CURL_TIMEOUT_RESOLVE 300 /* when using asynch methods, we allow this
                                    many seconds for a name resolve */
```

[↑ Back to docs](hostip_h_docs.md)


## M

### `MUST`

```
 *
 * The returned data *MUST* be "unlocked" with Curl_resolv_unlock() after
 * use, or we will leak memory!
```

[↑ Back to docs](hostip_h_docs.md)

### `mandatory`

```
  /*
   * fields from HTTPS RR, with the mandatory fields
   * first (priority, target), then the others in the
```

[↑ Back to docs](hostip_h_docs.md)

### `many`

```
#define CURL_TIMEOUT_RESOLVE 300 /* when using asynch methods, we allow this
                                    many seconds for a name resolve */

```

[↑ Back to docs](hostip_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip_h_docs.md)

### `memory`

```

/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
```

[↑ Back to docs](hostip_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip_h_docs.md)

### `methods`

```

#define CURL_TIMEOUT_RESOLVE 300 /* when using asynch methods, we allow this
                                    many seconds for a name resolve */
```

[↑ Back to docs](hostip_h_docs.md)

### `might`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip_h_docs.md)


## N

### `NULL`

```
 *
 * Returns a struct Curl_hash pointer on success, NULL on failure.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `Network`

```
 * required for storing all possible aliases and IP numbers is according to
 * Stevens' Unix Network Programming 2nd edition, p. 304: 8192 bytes!
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `name`

```

/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
```

[↑ Back to docs](hostip_h_docs.md)

### `new`

```

/* init a new dns cache */
void Curl_init_dnscache(struct Curl_hash *hash, size_t hashsize);
```

[↑ Back to docs](hostip_h_docs.md)

### `no_def_alpn`

```
  char *alpns; /* keytag = 1 */
  bool no_def_alpn; /* keytag = 2 */
  /*
```

[↑ Back to docs](hostip_h_docs.md)

### `not`

```
 * Curl_global_host_cache_init() initializes and sets up a global DNS cache.
 * Global DNS cache is general badness. Do not use. This will be removed ...
```

[↑ Back to docs](hostip_h_docs.md)

### `number`

```
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
 * required for storing all possible aliases and IP numbers is according to
 *...
```

[↑ Back to docs](hostip_h_docs.md)

### `numbers`

```
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
 * required for storing all possible aliases and IP numbers is according to
 *...
```

[↑ Back to docs](hostip_h_docs.md)


## O

### `OSF1`

```
/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
 * req...
```

[↑ Back to docs](hostip_h_docs.md)

### `octets`

```
  size_t len; /* raw encoded length */
  unsigned char *val; /* raw encoded octets */
  /*
```

[↑ Back to docs](hostip_h_docs.md)

### `off`

```
/*
 * Clean off entries from the cache
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `old`

```

/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
```

[↑ Back to docs](hostip_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip_h_docs.md)

### `order`

```
   * first (priority, target), then the others in the
   * order of the keytag numbers defined at
   * https://datatracker.ietf.org/doc/html/rfc9460#s...
```

[↑ Back to docs](hostip_h_docs.md)

### `org`

```
   * order of the keytag numbers defined at
   * https://datatracker.ietf.org/doc/html/rfc9460#section-14.3.2
   */
```

[↑ Back to docs](hostip_h_docs.md)

### `others`

```
   * fields from HTTPS RR, with the mandatory fields
   * first (priority, target), then the others in the
   * order of the keytag numbers defined at
```

[↑ Back to docs](hostip_h_docs.md)

### `out`

```
#endif
  /* timestamp == 0 -- permanent CURLOPT_RESOLVE entry (does not time out) */
  time_t timestamp;
```

[↑ Back to docs](hostip_h_docs.md)

### `outgoing`

```
 * Function provided by the resolver backend to set
 * outgoing interface to use for DNS requests
 */
```

[↑ Back to docs](hostip_h_docs.md)


## P

### `Populate`

```
/*
 * Populate the cache with specified entries from CURLOPT_RESOLVE.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `Programming`

```
 * required for storing all possible aliases and IP numbers is according to
 * Stevens' Unix Network Programming 2nd edition, p. 304: 8192 bytes!
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](hostip_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip_h_docs.md)

### `permanent`

```
#endif
  /* timestamp == 0 -- permanent CURLOPT_RESOLVE entry (does not time out) */
  time_t timestamp;
```

[↑ Back to docs](hostip_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip_h_docs.md)

### `pointer`

```
 *
 * Returns a struct Curl_hash pointer on success, NULL on failure.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `port`

```
  /*
   * we do not support ports (keytag = 3) as we do not support
   * port-switching yet
```

[↑ Back to docs](hostip_h_docs.md)

### `ports`

```
  /*
   * we do not support ports (keytag = 3) as we do not support
   * port-switching yet
```

[↑ Back to docs](hostip_h_docs.md)

### `possible`

```
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
 * required for storing all possible aliases and IP numbers is according to
 *...
```

[↑ Back to docs](hostip_h_docs.md)

### `previously`

```

/* unlock a previously resolved dns entry */
void Curl_resolv_unlock(struct Curl_easy *data,
```

[↑ Back to docs](hostip_h_docs.md)

### `printable`

```
/*
 * Curl_printable_address() returns a printable version of the 1st address
 * given in the 'ip' argument. The result will be stored in the buf that...
```

[↑ Back to docs](hostip_h_docs.md)

### `priority`

```
   * fields from HTTPS RR, with the mandatory fields
   * first (priority, target), then the others in the
   * order of the keytag numbers defined at
```

[↑ Back to docs](hostip_h_docs.md)

### `processing`

```
 * Curl_addrinfo_callback() is used when we build with any asynch specialty.
 * Handles end of async request processing. Inserts ai into hostcache whe...
```

[↑ Back to docs](hostip_h_docs.md)

### `protocol_connect`

```

CURLcode Curl_once_resolved(struct Curl_easy *data, bool *protocol_connect);

```

[↑ Back to docs](hostip_h_docs.md)

### `provided`

```
/*
 * Function provided by the resolver backend to set DNS servers to use.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `prune`

```

/* prune old entries from the DNS cache */
void Curl_hostcache_prune(struct Curl_easy *data);
```

[↑ Back to docs](hostip_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip_h_docs.md)


## R

### `Returns`

```
 *
 * Returns a struct Curl_hash pointer on success, NULL on failure.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `raw`

```
struct Curl_https_rrinfo {
  size_t len; /* raw encoded length */
  unsigned char *val; /* raw encoded octets */
```

[↑ Back to docs](hostip_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip_h_docs.md)

### `reference`

```
  time_t timestamp;
  /* use-counter, use Curl_resolv_unlock to release reference */
  long inuse;
```

[↑ Back to docs](hostip_h_docs.md)

### `release`

```
  time_t timestamp;
  /* use-counter, use Curl_resolv_unlock to release reference */
  long inuse;
```

[↑ Back to docs](hostip_h_docs.md)

### `removed`

```
 * Curl_global_host_cache_init() initializes and sets up a global DNS cache.
 * Global DNS cache is general badness. Do not use. This will be removed ...
```

[↑ Back to docs](hostip_h_docs.md)

### `request`

```
 * Curl_addrinfo_callback() is used when we build with any asynch specialty.
 * Handles end of async request processing. Inserts ai into hostcache whe...
```

[↑ Back to docs](hostip_h_docs.md)

### `requests`

```
 * Function provided by the resolver backend to set
 * outgoing interface to use for DNS requests
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `require`

```
/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
 * req...
```

[↑ Back to docs](hostip_h_docs.md)

### `required`

```
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
 * required for storing all possible aliases and IP numbers is according to
 *...
```

[↑ Back to docs](hostip_h_docs.md)

### `requirements`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip_h_docs.md)

### `resolve`

```
#define CURL_TIMEOUT_RESOLVE 300 /* when using asynch methods, we allow this
                                    many seconds for a name resolve */

```

[↑ Back to docs](hostip_h_docs.md)

### `resolve_t`

```
/* return codes */
enum resolve_t {
  CURLRESOLV_TIMEDOUT = -2,
```

[↑ Back to docs](hostip_h_docs.md)

### `resolved`

```
  long inuse;
  /* hostname port number that resolved to addr. */
  int hostport;
```

[↑ Back to docs](hostip_h_docs.md)

### `resolver`

```
/*
 * Function provided by the resolver backend to set DNS servers to use.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `result`

```
 * Curl_printable_address() returns a printable version of the 1st address
 * given in the 'ip' argument. The result will be stored in the buf that is...
```

[↑ Back to docs](hostip_h_docs.md)

### `return`

```
/*
 * Curl_resolv() returns an entry with the info for the specified host
 * and port.
```

[↑ Back to docs](hostip_h_docs.md)

### `returned`

```
 *
 * The returned data *MUST* be "unlocked" with Curl_resolv_unlock() after
 * use, or we will leak memory!
```

[↑ Back to docs](hostip_h_docs.md)

### `returns`

```
/*
 * Curl_resolv() returns an entry with the info for the specified host
 * and port.
```

[↑ Back to docs](hostip_h_docs.md)

### `rfc9460`

```
   * order of the keytag numbers defined at
   * https://datatracker.ietf.org/doc/html/rfc9460#section-14.3.2
   */
```

[↑ Back to docs](hostip_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `Stevens`

```
 * required for storing all possible aliases and IP numbers is according to
 * Stevens' Unix Network Programming 2nd edition, p. 304: 8192 bytes!
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `same`

```
 * source file. There are several versions of this function - for different
 * name resolve layers (selected at build-time). They all take this same s...
```

[↑ Back to docs](hostip_h_docs.md)

### `seconds`

```
#define CURL_TIMEOUT_RESOLVE 300 /* when using asynch methods, we allow this
                                    many seconds for a name resolve */

```

[↑ Back to docs](hostip_h_docs.md)

### `section`

```
   * order of the keytag numbers defined at
   * https://datatracker.ietf.org/doc/html/rfc9460#section-14.3.2
   */
```

[↑ Back to docs](hostip_h_docs.md)

### `seems`

```
/*
 * Curl_ipv6works() returns TRUE if IPv6 seems to work.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `selected`

```
 * source file. There are several versions of this function - for different
 * name resolve layers (selected at build-time). They all take this same s...
```

[↑ Back to docs](hostip_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip_h_docs.md)

### `servers`

```
/*
 * Function provided by the resolver backend to set DNS servers to use.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `set`

```

#include "curl_setup.h"
#include "hash.h"
```

[↑ Back to docs](hostip_h_docs.md)

### `setjmp`

```

#include <setjmp.h>

```

[↑ Back to docs](hostip_h_docs.md)

### `sets`

```
/*
 * Curl_global_host_cache_init() initializes and sets up a global DNS cache.
 * Global DNS cache is general badness. Do not use. This will be remov...
```

[↑ Back to docs](hostip_h_docs.md)

### `several`

```
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for differen...
```

[↑ Back to docs](hostip_h_docs.md)

### `share`

```
 * Global DNS cache is general badness. Do not use. This will be removed in
 * a future version. Use the share interface instead!
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip_h_docs.md)

### `size_t`

```
struct Curl_https_rrinfo {
  size_t len; /* raw encoded length */
  unsigned char *val; /* raw encoded octets */
```

[↑ Back to docs](hostip_h_docs.md)

### `sockets`

```
  int hostport;
  /* hostname that resolved to addr. may be NULL (unix domain sockets). */
  char hostname[1];
```

[↑ Back to docs](hostip_h_docs.md)

### `socks`

```
int Curl_resolv_getsock(struct Curl_easy *data,
                        curl_socket_t *socks);

```

[↑ Back to docs](hostip_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip_h_docs.md)

### `source`

```
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for differen...
```

[↑ Back to docs](hostip_h_docs.md)

### `specialty`

```
/*
 * Curl_addrinfo_callback() is used when we build with any asynch specialty.
 * Handles end of async request processing. Inserts ai into hostcache ...
```

[↑ Back to docs](hostip_h_docs.md)

### `specified`

```
/*
 * Curl_resolv() returns an entry with the info for the specified host
 * and port.
```

[↑ Back to docs](hostip_h_docs.md)

### `status`

```
 * Handles end of async request processing. Inserts ai into hostcache when
 * status is CURL_ASYNC_SUCCESS. Twiddles fields in conn to indicate async
...
```

[↑ Back to docs](hostip_h_docs.md)

### `stdint`

```
#ifdef USE_HTTPSRR
# include <stdint.h>
#endif
```

[↑ Back to docs](hostip_h_docs.md)

### `storage`

```
 *
 * Returns the Curl_dns_entry entry pointer or NULL if the storage failed.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `stored`

```
 * Curl_printable_address() returns a printable version of the 1st address
 * given in the 'ip' argument. The result will be stored in the buf that is...
```

[↑ Back to docs](hostip_h_docs.md)

### `stores`

```
/*
 * Curl_cache_addr() stores a 'Curl_addrinfo' struct in the DNS cache.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `storing`

```
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
 * required for storing all possible aliases and IP numbers is according to
 *...
```

[↑ Back to docs](hostip_h_docs.md)

### `struct`

```

/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
```

[↑ Back to docs](hostip_h_docs.md)

### `structs`

```

/* Allocate enough memory to hold the full name information structs and
 * everything. OSF1 is known to require at least 8872 bytes. The buffer
```

[↑ Back to docs](hostip_h_docs.md)

### `success`

```
 *
 * Returns a struct Curl_hash pointer on success, NULL on failure.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `successful`

```
 * status is CURL_ASYNC_SUCCESS. Twiddles fields in conn to indicate async
 * request completed whether successful or failed.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `support`

```
  /*
   * we do not support ports (keytag = 3) as we do not support
   * port-switching yet
```

[↑ Back to docs](hostip_h_docs.md)

### `switching`

```
   * we do not support ports (keytag = 3) as we do not support
   * port-switching yet
   */
```

[↑ Back to docs](hostip_h_docs.md)

### `synch`

```

#define CURL_TIMEOUT_RESOLVE 300 /* when using asynch methods, we allow this
                                    many seconds for a name resolve */
```

[↑ Back to docs](hostip_h_docs.md)


## T

### `TRUE`

```
/*
 * Curl_ipv6works() returns TRUE if IPv6 seems to work.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip_h_docs.md)

### `There`

```
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for differen...
```

[↑ Back to docs](hostip_h_docs.md)

### `They`

```
 * source file. There are several versions of this function - for different
 * name resolve layers (selected at build-time). They all take this same s...
```

[↑ Back to docs](hostip_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip_h_docs.md)

### `Twiddles`

```
 * Handles end of async request processing. Inserts ai into hostcache when
 * status is CURL_ASYNC_SUCCESS. Twiddles fields in conn to indicate async
...
```

[↑ Back to docs](hostip_h_docs.md)

### `take`

```
 * source file. There are several versions of this function - for different
 * name resolve layers (selected at build-time). They all take this same s...
```

[↑ Back to docs](hostip_h_docs.md)

### `target`

```
   * fields from HTTPS RR, with the mandatory fields
   * first (priority, target), then the others in the
   * order of the keytag numbers defined at
```

[↑ Back to docs](hostip_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip_h_docs.md)

### `that`

```
  long inuse;
  /* hostname port number that resolved to addr. */
  int hostport;
```

[↑ Back to docs](hostip_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip_h_docs.md)

### `then`

```
   * fields from HTTPS RR, with the mandatory fields
   * first (priority, target), then the others in the
   * order of the keytag numbers defined at
```

[↑ Back to docs](hostip_h_docs.md)

### `they`

```
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip_h_docs.md)

### `threadsafe`

```

/* IPv4 threadsafe resolve function used for synch and asynch builds */
struct Curl_addrinfo *Curl_ipv4_resolve_r(const char *hostname, int port);
```

[↑ Back to docs](hostip_h_docs.md)

### `time`

```
#include "curl_addrinfo.h"
#include "timeval.h" /* for timediff_t */
#include "asyn.h"
```

[↑ Back to docs](hostip_h_docs.md)

### `time_t`

```
  /* timestamp == 0 -- permanent CURLOPT_RESOLVE entry (does not time out) */
  time_t timestamp;
  /* use-counter, use Curl_resolv_unlock to release ...
```

[↑ Back to docs](hostip_h_docs.md)

### `timediff_t`

```
#include "curl_addrinfo.h"
#include "timeval.h" /* for timediff_t */
#include "asyn.h"
```

[↑ Back to docs](hostip_h_docs.md)

### `timeoutms`

```
                                   struct Curl_dns_entry **dnsentry,
                                   timediff_t timeoutms);

```

[↑ Back to docs](hostip_h_docs.md)

### `timestamp`

```
#endif
  /* timestamp == 0 -- permanent CURLOPT_RESOLVE entry (does not time out) */
  time_t timestamp;
```

[↑ Back to docs](hostip_h_docs.md)

### `timeval`

```
#include "curl_addrinfo.h"
#include "timeval.h" /* for timediff_t */
#include "asyn.h"
```

[↑ Back to docs](hostip_h_docs.md)

### `to`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip_h_docs.md)


## U

### `USE_HTTPSRR`

```

#ifdef USE_HTTPSRR
# include <stdint.h>
```

[↑ Back to docs](hostip_h_docs.md)

### `USE_IPV6`

```

#ifdef USE_IPV6
/*
```

[↑ Back to docs](hostip_h_docs.md)

### `Unix`

```
 * required for storing all possible aliases and IP numbers is according to
 * Stevens' Unix Network Programming 2nd edition, p. 304: 8192 bytes!
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `Use`

```
 * Global DNS cache is general badness. Do not use. This will be removed in
 * a future version. Use the share interface instead!
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `uint16_t`

```
   */
  uint16_t priority;
  char *target;
```

[↑ Back to docs](hostip_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `unix`

```
  int hostport;
  /* hostname that resolved to addr. may be NULL (unix domain sockets). */
  char hostname[1];
```

[↑ Back to docs](hostip_h_docs.md)

### `unlock`

```
  time_t timestamp;
  /* use-counter, use Curl_resolv_unlock to release reference */
  long inuse;
```

[↑ Back to docs](hostip_h_docs.md)

### `unlocked`

```
 *
 * The returned data *MUST* be "unlocked" with Curl_resolv_unlock() after
 * use, or we will leak memory!
```

[↑ Back to docs](hostip_h_docs.md)

### `unsigned`

```
  size_t len; /* raw encoded length */
  unsigned char *val; /* raw encoded octets */
  /*
```

[↑ Back to docs](hostip_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip_h_docs.md)

### `used`

```

/* IPv4 threadsafe resolve function used for synch and asynch builds */
struct Curl_addrinfo *Curl_ipv4_resolve_r(const char *hostname, int port);
```

[↑ Back to docs](hostip_h_docs.md)

### `using`

```

#define CURL_TIMEOUT_RESOLVE 300 /* when using asynch methods, we allow this
                                    many seconds for a name resolve */
```

[↑ Back to docs](hostip_h_docs.md)


## V

### `val`

```
#include "curl_addrinfo.h"
#include "timeval.h" /* for timediff_t */
#include "asyn.h"
```

[↑ Back to docs](hostip_h_docs.md)

### `version`

```
 * Global DNS cache is general badness. Do not use. This will be removed in
 * a future version. Use the share interface instead!
 *
```

[↑ Back to docs](hostip_h_docs.md)

### `versions`

```
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for differen...
```

[↑ Back to docs](hostip_h_docs.md)

### `void`

```
 */
struct Curl_hash *Curl_global_host_cache_init(void);

```

[↑ Back to docs](hostip_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip_h_docs.md)

### `waitp`

```
                                       int port,
                                       int *waitp);

```

[↑ Back to docs](hostip_h_docs.md)

### `what`

```
/*
 * Curl_ipvalid() checks what CURL_IPRESOLVE_* requirements that might've
 * been set and returns TRUE if they are OK.
```

[↑ Back to docs](hostip_h_docs.md)

### `when`

```

#define CURL_TIMEOUT_RESOLVE 300 /* when using asynch methods, we allow this
                                    many seconds for a name resolve */
```

[↑ Back to docs](hostip_h_docs.md)

### `whether`

```
 * status is CURL_ASYNC_SUCCESS. Twiddles fields in conn to indicate async
 * request completed whether successful or failed.
 */
```

[↑ Back to docs](hostip_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip_h_docs.md)

### `will`

```
 * Curl_global_host_cache_init() initializes and sets up a global DNS cache.
 * Global DNS cache is general badness. Do not use. This will be removed ...
```

[↑ Back to docs](hostip_h_docs.md)

### `with`

```
  /*
   * fields from HTTPS RR, with the mandatory fields
   * first (priority, target), then the others in the
```

[↑ Back to docs](hostip_h_docs.md)

### `within`

```
/*
 * Curl_getaddrinfo() is the generic low-level name resolve API within this
 * source file. There are several versions of this function - for diffe...
```

[↑ Back to docs](hostip_h_docs.md)

### `work`

```
 * required for storing all possible aliases and IP numbers is according to
 * Stevens' Unix Network Programming 2nd edition, p. 304: 8192 bytes!
 */
```

[↑ Back to docs](hostip_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip_h_docs.md)

### `yet`

```
   * we do not support ports (keytag = 3) as we do not support
   * port-switching yet
   */
```

[↑ Back to docs](hostip_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
