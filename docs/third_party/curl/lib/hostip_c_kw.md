# Keywords Index: hostip.c

**Source:** `third_party/curl/lib/hostip.c`
**Total Keywords:** 500

---


## A

### `AF_INET`

```
  switch(ai->ai_family) {
  case AF_INET: {
    const struct sockaddr_in *sa4 = (const void *)ai->ai_addr;
```

[↑ Back to docs](hostip_c_docs.md)

### `AF_INET6`

```
#ifdef USE_IPV6
  case AF_INET6: {
    const struct sockaddr_in6 *sa6 = (const void *)ai->ai_addr;
```

[↑ Back to docs](hostip_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip_c_docs.md)

### `API`

```
 * Windows, and then the name resolve will be done in a new thread, and the
 * supported API will be the same as for ares-builds.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `Added`

```
#ifndef CURL_DISABLE_VERBOSE_STRINGS
      infof(data, "Added %.*s:%d:%s to DNS cache%s",
            (int)hlen, host_begin, port, addresses,
```

[↑ Back to docs](hostip_c_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `abort`

```
    /* alarm() makes a signal get sent when the timeout fires off, and that
       will abort system calls */
    prev_alarm = alarm(curlx_sltoui(time...
```

[↑ Back to docs](hostip_c_docs.md)

### `about`

```
     This should be the last thing we do before calling Curl_resolv(),
     as otherwise we would have to worry about variables that get modified
    ...
```

[↑ Back to docs](hostip_c_docs.md)

### `account`

```
 * that. The host may not be able to resolve IPv6, but we do not really have to
 * take that into account. Hosts that are not IPv6-enabled have CURLRE...
```

[↑ Back to docs](hostip_c_docs.md)

### `active`

```
  if(!prev_alarm)
    /* deactivate a possibly active alarm before uninstalling the handler */
    alarm(0);
```

[↑ Back to docs](hostip_c_docs.md)

### `actual`

```
create_hostcache_id(const char *name,
                    size_t nlen, /* 0 or actual name length */
                    int port, char *ptr, size_t b...
```

[↑ Back to docs](hostip_c_docs.md)

### `actually`

```
  if(!timeout)
    /* USE_ALARM_TIMEOUT defined, but no timeout actually requested */
    return Curl_resolv(data, hostname, port, TRUE, entry);
```

[↑ Back to docs](hostip_c_docs.md)

### `adding`

```
            entry is not necessarily marked as permanent.
         3. when adding a non-permanent entry, we want it to remove and
            replace ...
```

[↑ Back to docs](hostip_c_docs.md)

### `addr`

```
 *
 * CURLRES_IPV6 - this host has getaddrinfo() and family, and thus we use
 * that. The host may not be able to resolve IPv6, but we do not really h...
```

[↑ Back to docs](hostip_c_docs.md)

### `addr_begin`

```
#endif
      char *addr_begin;
      char *addr_end;
```

[↑ Back to docs](hostip_c_docs.md)

### `addr_end`

```
      char *addr_begin;
      char *addr_end;
      char *port_ptr;
```

[↑ Back to docs](hostip_c_docs.md)

### `address`

```
/*
 * Curl_printable_address() stores a printable version of the 1st address
 * given in the 'ai' argument. The result will be stored in the buf that ...
```

[↑ Back to docs](hostip_c_docs.md)

### `addresses`

```
/*
 * Return # of addresses in a Curl_addrinfo struct
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `after`

```
 *
 * The returned data *MUST* be "unlocked" with Curl_resolv_unlock() after
 * use, or we will leak memory!
```

[↑ Back to docs](hostip_c_docs.md)

### `again`

```
 * function is used. You MUST call Curl_resolv_unlock() later (when you are
 * done using this struct) to decrease the counter again.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `age`

```
  if(c->timestamp) {
    /* age in seconds */
    time_t age = prune->now - c->timestamp;
```

[↑ Back to docs](hostip_c_docs.md)

### `ai_addr`

```
  case AF_INET: {
    const struct sockaddr_in *sa4 = (const void *)ai->ai_addr;
    const struct in_addr *ipaddr4 = &sa4->sin_addr;
```

[↑ Back to docs](hostip_c_docs.md)

### `ai_addrlen`

```
  ca->ai_protocol  = IPPROTO_TCP;
  ca->ai_addrlen   = (curl_socklen_t)ss_size;
  ca->ai_next      = NULL;
```

[↑ Back to docs](hostip_c_docs.md)

### `ai_canonname`

```
  memcpy(ca->ai_addr, &sa6, ss_size);
  ca->ai_canonname = (char *)ca->ai_addr + ss_size;
  strcpy(ca->ai_canonname, name);
```

[↑ Back to docs](hostip_c_docs.md)

### `ai_family`

```

  switch(ai->ai_family) {
  case AF_INET: {
```

[↑ Back to docs](hostip_c_docs.md)

### `ai_flags`

```

  ca->ai_flags     = 0;
  ca->ai_family    = AF_INET6;
```

[↑ Back to docs](hostip_c_docs.md)

### `ai_next`

```
      }
      addr = addr->ai_next;
    }
```

[↑ Back to docs](hostip_c_docs.md)

### `ai_protocol`

```
  ca->ai_socktype  = SOCK_STREAM;
  ca->ai_protocol  = IPPROTO_TCP;
  ca->ai_addrlen   = (curl_socklen_t)ss_size;
```

[↑ Back to docs](hostip_c_docs.md)

### `ai_socktype`

```
  ca->ai_family    = AF_INET6;
  ca->ai_socktype  = SOCK_STREAM;
  ca->ai_protocol  = IPPROTO_TCP;
```

[↑ Back to docs](hostip_c_docs.md)

### `alarm`

```
  defined(GLOBAL_INIT_IS_THREADSAFE)
/* alarm-based timeouts can only be used with all the dependencies satisfied */
#define USE_ALARM_TIMEOUT
```

[↑ Back to docs](hostip_c_docs.md)

### `alarm_set`

```
    /* the alarm period is counted in even number of seconds */
    unsigned long alarm_set = (unsigned long)(prev_alarm - elapsed_secs);

```

[↑ Back to docs](hostip_c_docs.md)

### `alarmfunc`

```
CURL_NORETURN static
void alarmfunc(int sig)
{
```

[↑ Back to docs](hostip_c_docs.md)

### `alen`

```
      while(*end_ptr) {
        size_t alen;
        struct Curl_addrinfo *ai;
```

[↑ Back to docs](hostip_c_docs.md)

### `alive`

```
        /* release the returned reference; the cache itself will keep the
         * entry alive: */
        dns->inuse--;
```

[↑ Back to docs](hostip_c_docs.md)

### `all`

```
  defined(GLOBAL_INIT_IS_THREADSAFE)
/* alarm-based timeouts can only be used with all the dependencies satisfied */
#define USE_ALARM_TIMEOUT
```

[↑ Back to docs](hostip_c_docs.md)

### `alloc`

```
 * Create a hostcache id string for the provided host + port, to be used by
 * the DNS caching. Without alloc. Return length of the id string.
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `allow`

```
                           int port,
                           bool allowDOH,
                           struct Curl_dns_entry **entry)
```

[↑ Back to docs](hostip_c_docs.md)

### `allows`

```
  }
  /* This allows us to time-out from the name resolver, as the timeout
     will generate a signal and we will siglongjmp() from that here.
```

[↑ Back to docs](hostip_c_docs.md)

### `alpns`

```
        free(dns->hinfo->target);
      if(dns->hinfo->alpns)
        free(dns->hinfo->alpns);
```

[↑ Back to docs](hostip_c_docs.md)

### `already`

```
/*
 * Prune the DNS cache. This assumes that a lock has already been taken.
 * Returns the 'age' of the oldest still kept entry.
```

[↑ Back to docs](hostip_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip_c_docs.md)

### `any`

```
 *
 * If any of the two previous are defined, CURLRES_ASYNCH is defined too. If
 * libcurl is not built to use an asynchronous resolver, CURLRES_SYNCH...
```

[↑ Back to docs](hostip_c_docs.md)

### `app`

```
 * Library-wide function for pruning the DNS cache. This function takes and
 * returns the appropriate locks.
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `application`

```
 * This signal handler jumps back into the main libcurl code and continues
 * execution. This effectively causes the remainder of the application to r...
```

[↑ Back to docs](hostip_c_docs.md)

### `appropriate`

```
 * Library-wide function for pruning the DNS cache. This function takes and
 * returns the appropriate locks.
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip_c_docs.md)

### `ares`

```
 *
 * CURLRES_ARES - is defined if libcurl is built to use c-ares for
 * asynchronous name resolves. This can be Windows or *nix.
```

[↑ Back to docs](hostip_c_docs.md)

### `argument`

```
 * Curl_printable_address() stores a printable version of the 1st address
 * given in the 'ai' argument. The result will be stored in the buf that is
...
```

[↑ Back to docs](hostip_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](hostip_c_docs.md)

### `array`

```

      /* build a plain array of Curl_addrinfo pointers */
      nodes[0] = *addr;
```

[↑ Back to docs](hostip_c_docs.md)

### `as`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip_c_docs.md)

### `assumes`

```
/*
 * Prune the DNS cache. This assumes that a lock has already been taken.
 * Returns the 'age' of the oldest still kept entry.
```

[↑ Back to docs](hostip_c_docs.md)

### `asyn`

```
 * CURLRES_ARES - is defined if libcurl is built to use c-ares for
 * asynchronous name resolves. This can be Windows or *nix.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `async`

```
 * CURLRES_ARES - is defined if libcurl is built to use c-ares for
 * asynchronous name resolves. This can be Windows or *nix.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `asynch`

```
 * CURLRES_ARES - is defined if libcurl is built to use c-ares for
 * asynchronous name resolves. This can be Windows or *nix.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `asynchronous`

```
 * CURLRES_ARES - is defined if libcurl is built to use c-ares for
 * asynchronous name resolves. This can be Windows or *nix.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `asynchronously`

```
      if(respwait) {
        /* the response to our resolve call will come asynchronously at
           a later time, good or bad */
```

[↑ Back to docs](hostip_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_c_docs.md)


## B

### `Bad`

```
      if(!host_end) {
        infof(data, "Bad syntax CURLOPT_RESOLVE removal entry '%s'",
              hostp->data);
```

[↑ Back to docs](hostip_c_docs.md)

### `Beware`

```
#ifdef USE_ALARM_TIMEOUT
/* Beware this is a global and unique instance. This is used to store the
   return address that we can jump back to from ins...
```

[↑ Back to docs](hostip_c_docs.md)

### `back`

```
 *
 * The two asynchronous name resolver backends are implemented in:
 * asyn-ares.c   - functions for ares-using name resolves
```

[↑ Back to docs](hostip_c_docs.md)

### `backends`

```
 *
 * The two asynchronous name resolver backends are implemented in:
 * asyn-ares.c   - functions for ares-using name resolves
```

[↑ Back to docs](hostip_c_docs.md)

### `bad`

```
        /* the response to our resolve call will come asynchronously at
           a later time, good or bad */
        /* First, check that we have n...
```

[↑ Back to docs](hostip_c_docs.md)

### `bail`

```
        /* Check what IP specifics the app has requested and if we can provide
         * it. If not, bail out. */
        if(!Curl_ipvalid(data, conn...
```

[↑ Back to docs](hostip_c_docs.md)

### `based`

```
  defined(GLOBAL_INIT_IS_THREADSAFE)
/* alarm-based timeouts can only be used with all the dependencies satisfied */
#define USE_ALARM_TIMEOUT
```

[↑ Back to docs](hostip_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip_c_docs.md)

### `because`

```
            but if it is close to expire, then by the time next http
            request is made, it can get expired and pruned because old
          ...
```

[↑ Back to docs](hostip_c_docs.md)

### `been`

```
/*
 * Prune the DNS cache. This assumes that a lock has already been taken.
 * Returns the 'age' of the oldest still kept entry.
```

[↑ Back to docs](hostip_c_docs.md)

### `before`

```
  if(dns && (data->set.dns_cache_timeout != -1)) {
    /* See whether the returned entry is stale. Done before we release lock */
    struct hostcache...
```

[↑ Back to docs](hostip_c_docs.md)

### `behavior`

```
#ifdef SA_RESTART
    /* HPUX does not have SA_RESTART but defaults to that behavior! */
    sigact.sa_flags &= ~SA_RESTART;
```

[↑ Back to docs](hostip_c_docs.md)

### `being`

```
      infof(data, "Hostname in DNS cache was stale, zapped");
      dns = NULL; /* the memory deallocation is being handled by the hash */
      Curl_...
```

[↑ Back to docs](hostip_c_docs.md)

### `big`

```
 * given in the 'ai' argument. The result will be stored in the buf that is
 * bufsize bytes big.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `bits`

```
#ifndef CURL_DISABLE_DOH
  conn->bits.doh = FALSE; /* default is not */
#else
```

[↑ Back to docs](hostip_c_docs.md)

### `bool`

```
    int pf = PF_INET;
    bool found = false;
    struct Curl_addrinfo *addr = dns->addr;
```

[↑ Back to docs](hostip_c_docs.md)

### `brackets`

```

        /* allow IP(v6) address within [brackets] */
        if(*addr_begin == '[') {
```

[↑ Back to docs](hostip_c_docs.md)

### `break`

```
    (void)Curl_inet_ntop(ai->ai_family, (const void *)ipaddr4, buf, bufsize);
    break;
  }
```

[↑ Back to docs](hostip_c_docs.md)

### `buf`

```
 * Curl_printable_address() stores a printable version of the 1st address
 * given in the 'ai' argument. The result will be stored in the buf that is
...
```

[↑ Back to docs](hostip_c_docs.md)

### `buffer`

```
 *
 * If the conversion fails, the target buffer is empty.
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `buflen`

```
                    size_t nlen, /* 0 or actual name length */
                    int port, char *ptr, size_t buflen)
{
```

[↑ Back to docs](hostip_c_docs.md)

### `bufsize`

```
 * given in the 'ai' argument. The result will be stored in the buf that is
 * bufsize bytes big.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `build`

```
 * Windows, and then the name resolve will be done in a new thread, and the
 * supported API will be the same as for ares-builds.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `builds`

```
 * Windows, and then the name resolve will be done in a new thread, and the
 * supported API will be the same as for ares-builds.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `built`

```
 *
 * CURLRES_ARES - is defined if libcurl is built to use c-ares for
 * asynchronous name resolves. This can be Windows or *nix.
```

[↑ Back to docs](hostip_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip_c_docs.md)

### `by`

```
 * given in the 'ai' argument. The result will be stored in the buf that is
 * bufsize bytes big.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `bytes`

```
 * given in the 'ai' argument. The result will be stored in the buf that is
 * bufsize bytes big.
 *
```

[↑ Back to docs](hostip_c_docs.md)


## C

### `COMPILE`

```
 *
 * The main COMPILE-TIME DEFINES to keep in mind when reading the host*.c
 * source file are these:
```

[↑ Back to docs](hostip_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLE_COULDNT_RESOLVE_HOST`

```
    host_or_proxy = "host";
    result = CURLE_COULDNT_RESOLVE_HOST;
  }
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLE_COULDNT_RESOLVE_PROXY`

```
    host_or_proxy = "proxy";
    result = CURLE_COULDNT_RESOLVE_PROXY;
  }
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLE_OK`

```
{
  CURLcode result = CURLE_OK;
  const int num_addrs = num_addresses(*addr);
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
      else
        result = CURLE_OUT_OF_MEMORY;
      free(nodes);
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLE_SETOPT_OPTION_SYNTAX`

```
        Curl_freeaddrinfo(head);
        return CURLE_SETOPT_OPTION_SYNTAX;
      }
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLOPT_RESOLVE`

```
  if(dns->timestamp == 0)
    dns->timestamp = 1;   /* zero indicates permanent CURLOPT_RESOLVE entry */
  dns->hostport = port;
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLRESOLV_ERROR`

```
 *
 * CURLRESOLV_ERROR   (-1) = error, no pointer
 * CURLRESOLV_RESOLVED (0) = OK, pointer provided
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLRESOLV_PENDING`

```
 * CURLRESOLV_RESOLVED (0) = OK, pointer provided
 * CURLRESOLV_PENDING  (1) = waiting for response, no pointer
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLRESOLV_RESOLVED`

```
 * CURLRESOLV_ERROR   (-1) = error, no pointer
 * CURLRESOLV_RESOLVED (0) = OK, pointer provided
 * CURLRESOLV_PENDING  (1) = waiting for response, no...
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLRESOLV_TIMEDOUT`

```
 *
 * CURLRESOLV_TIMEDOUT(-2) = warning, time too short or previous alarm expired
 * CURLRESOLV_ERROR   (-1) = error, no pointer
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLRES_`

```

#if defined(CURLRES_SYNCH) &&                   \
  defined(HAVE_ALARM) &&                        \
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLRES_ARES`

```
 *
 * CURLRES_ARES - is defined if libcurl is built to use c-ares for
 * asynchronous name resolves. This can be Windows or *nix.
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLRES_ASYNCH`

```
 *
 * If any of the two previous are defined, CURLRES_ASYNCH is defined too. If
 * libcurl is not built to use an asynchronous resolver, CURLRES_SYNCH...
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLRES_IPV4`

```
 * that. The host may not be able to resolve IPv6, but we do not really have to
 * take that into account. Hosts that are not IPv6-enabled have CURLRE...
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLRES_IPV6`

```
 *
 * CURLRES_IPV6 - this host has getaddrinfo() and family, and thus we use
 * that. The host may not be able to resolve IPv6, but we do not really h...
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLRES_SYNCH`

```

#if defined(CURLRES_SYNCH) &&                   \
  defined(HAVE_ALARM) &&                        \
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLRES_THREADED`

```
 *
 * CURLRES_THREADED - is defined if libcurl is built to run under (native)
 * Windows, and then the name resolve will be done in a new thread, and ...
```

[↑ Back to docs](hostip_c_docs.md)

### `CURL_DISABLE_DOH`

```
  *entry = NULL;
#ifndef CURL_DISABLE_DOH
  conn->bits.doh = FALSE; /* default is not */
```

[↑ Back to docs](hostip_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#ifndef CURL_DISABLE_PROXY
  struct connectdata *conn = data->conn;
```

[↑ Back to docs](hostip_c_docs.md)

### `CURL_DISABLE_SHUFFLE_DNS`

```

#ifndef CURL_DISABLE_SHUFFLE_DNS
/*
```

[↑ Back to docs](hostip_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#ifndef CURL_DISABLE_VERBOSE_STRINGS
static void show_resolve_info(struct Curl_easy *data,
```

[↑ Back to docs](hostip_c_docs.md)

### `CURL_IPRESOLVE_V6`

```
#ifdef PF_INET6
    if(data->conn->ip_version == CURL_IPRESOLVE_V6)
      pf = PF_INET6;
```

[↑ Back to docs](hostip_c_docs.md)

### `CURL_IPRESOLVE_WHATEVER`

```
  /* See if the returned entry matches the required resolve mode */
  if(dns && data->conn->ip_version != CURL_IPRESOLVE_WHATEVER) {
    int pf = PF_I...
```

[↑ Back to docs](hostip_c_docs.md)

### `CURL_LOCK_ACCESS_SINGLE`

```
  if(data->share)
    Curl_share_lock(data, CURL_LOCK_DATA_DNS, CURL_LOCK_ACCESS_SINGLE);

```

[↑ Back to docs](hostip_c_docs.md)

### `CURL_LOCK_DATA_DNS`

```
  if(data->share)
    Curl_share_lock(data, CURL_LOCK_DATA_DNS, CURL_LOCK_ACCESS_SINGLE);

```

[↑ Back to docs](hostip_c_docs.md)

### `CURL_NORETURN`

```
 */
CURL_NORETURN static
void alarmfunc(int sig)
```

[↑ Back to docs](hostip_c_docs.md)

### `CURL_SOCKET_BAD`

```
    curl_socket_t s = socket(PF_INET6, SOCK_DGRAM, 0);
    if(s == CURL_SOCKET_BAD)
      /* an IPv6 address was requested but we cannot get/use one *...
```

[↑ Back to docs](hostip_c_docs.md)

### `CURLcode`

```

UNITTEST CURLcode Curl_shuffle_addr(struct Curl_easy *data,
                                    struct Curl_addrinfo **addr);
```

[↑ Back to docs](hostip_c_docs.md)

### `Call`

```

/* Call this function after Curl_connect() has returned async=TRUE and
   then a successful name resolve has been received.
```

[↑ Back to docs](hostip_c_docs.md)

### `Check`

```
      else {
        /* Check what IP specifics the app has requested and if we can provide
         * it. If not, bail out. */
```

[↑ Back to docs](hostip_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `Could`

```
      if(error) {
        failf(data, "Couldn't parse CURLOPT_RESOLVE entry '%s'",
              hostp->data);
```

[↑ Back to docs](hostip_c_docs.md)

### `Couldn`

```
      if(error) {
        failf(data, "Couldn't parse CURLOPT_RESOLVE entry '%s'",
              hostp->data);
```

[↑ Back to docs](hostip_c_docs.md)

### `Create`

```
/*
 * Create a hostcache id string for the provided host + port, to be used by
 * the DNS caching. Without alloc. Return length of the id string.
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_addrinfo`

```
 */
void Curl_printable_address(const struct Curl_addrinfo *ai, char *buf,
                            size_t bufsize)
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_cache_addr`

```
/*
 * Curl_cache_addr() stores a 'Curl_addrinfo' struct in the DNS cache.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_conncache_remove_conn`

```
    Curl_detach_connection(data);
    Curl_conncache_remove_conn(data, conn, TRUE);
    Curl_disconnect(data, conn, TRUE);
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_connect`

```

/* Call this function after Curl_connect() has returned async=TRUE and
   then a successful name resolve has been received.
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_detach_connection`

```
  if(result) {
    Curl_detach_connection(data);
    Curl_conncache_remove_conn(data, conn, TRUE);
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_disconnect`

```
    Curl_conncache_remove_conn(data, conn, TRUE);
    Curl_disconnect(data, conn, TRUE);
  }
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_dns_entry`

```
static void show_resolve_info(struct Curl_easy *data,
                              struct Curl_dns_entry *dns);
#else
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_doh`

```
      else if(allowDOH && data->set.doh && !ipnum)
        addr = Curl_doh(data, hostname, port, &respwait);
#endif
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_doh_is_resolved`

```
  if(data->conn->bits.doh) {
    result = Curl_doh_is_resolved(data, dns);
  }
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_dyn_add`

```
      if(Curl_dyn_len(d))
        result = Curl_dyn_addn(d, ", ", 2);
      if(!result)
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_dyn_addn`

```
      if(Curl_dyn_len(d))
        result = Curl_dyn_addn(d, ", ", 2);
      if(!result)
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_dyn_free`

```
fail:
  Curl_dyn_free(&out[0]);
#ifdef CURLRES_IPV6
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_dyn_init`

```

  Curl_dyn_init(&out[0], 1024);
#ifdef CURLRES_IPV6
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_dyn_len`

```
      Curl_printable_address(a, buf, sizeof(buf));
      if(Curl_dyn_len(d))
        result = Curl_dyn_addn(d, ", ", 2);
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_dyn_ptr`

```
  infof(data, "IPv6: %s",
        (Curl_dyn_len(&out[1]) ? Curl_dyn_ptr(&out[1]) : "(none)"));
#endif
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_easy`

```
#ifndef CURL_DISABLE_VERBOSE_STRINGS
static void show_resolve_info(struct Curl_easy *data,
                              struct Curl_dns_entry *dns);
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_fetch_addr`

```
/*
 * Curl_fetch_addr() fetches a 'Curl_dns_entry' already in the DNS cache.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_freeaddrinfo`

```
        /* returned failure, bail out nicely */
        Curl_freeaddrinfo(addr);
      else {
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_getaddrinfo`

```
          return CURLRESOLV_ERROR;
        /* If Curl_getaddrinfo() returns NULL, 'respwait' might be set to a
           non-zero value indicating th...
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_hash`

```
static time_t
hostcache_prune(struct Curl_hash *hostcache, int cache_timeout,
                time_t now)
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_hash_add`

```
  /* Store the resolved data in our DNS cache. */
  dns2 = Curl_hash_add(data->dns.hostcache, entry_id, entry_len + 1,
                       (void *)...
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_hash_clean`

```

  Curl_hash_clean_with_criterium(hostcache,
                                 (void *) &user,
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_hash_clean_with_criterium`

```

  Curl_hash_clean_with_criterium(hostcache,
                                 (void *) &user,
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_hash_delete`

```
      dns = NULL; /* the memory deallocation is being handled by the hash */
      Curl_hash_delete(data->dns.hostcache, entry_id, entry_len + 1);
   ...
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_hash_init`

```
{
  Curl_hash_init(hash, size, Curl_hash_str, Curl_str_key_compare,
                 freednsentry);
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_hash_pick`

```
  /* See if it is already in our dns cache */
  dns = Curl_hash_pick(data->dns.hostcache, entry_id, entry_len + 1);

```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_hash_str`

```
{
  Curl_hash_init(hash, size, Curl_hash_str, Curl_str_key_compare,
                 freednsentry);
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_host_is_ipnum`

```
/*
 * Curl_host_is_ipnum() returns TRUE if the given string is a numerical IPv4
 * (or IPv6 if supported) address.
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_hostcache_clean`

```
/*
 * Curl_hostcache_clean()
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_hostcache_prune`

```
 */
void Curl_hostcache_prune(struct Curl_easy *data)
{
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_inet_ntop`

```
    const struct in_addr *ipaddr4 = &sa4->sin_addr;
    (void)Curl_inet_ntop(ai->ai_family, (const void *)ipaddr4, buf, bufsize);
    break;
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_inet_pton`

```

  (void)Curl_inet_pton(AF_INET6, "::1", ipv6);
  memcpy(&sa6.sin6_addr, ipv6, sizeof(ipv6));
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_init_dnscache`

```
/*
 * Curl_init_dnscache() inits a new DNS cache.
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_ip2addr`

```
      /* This is a dotted IP address 123.123.123.123-style */
      addr = Curl_ip2addr(AF_INET, &in, hostname, port);
      if(!addr)
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_ipv6works`

```
/*
 * Curl_ipv6works() returns TRUE if IPv6 seems to work.
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_ipvalid`

```
         * it. If not, bail out. */
        if(!Curl_ipvalid(data, conn))
          return CURLRESOLV_ERROR;
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_loadhostpairs`

```

CURLcode Curl_loadhostpairs(struct Curl_easy *data)
{
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_nop_stmt`

```
#else
#define show_resolve_info(x,y) Curl_nop_stmt
#endif
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_now`

```
    /* there was an alarm() set before us, now put it back */
    timediff_t elapsed_secs = Curl_timediff(Curl_now(),
                                ...
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_once_resolved`

```
   resolve failure */
CURLcode Curl_once_resolved(struct Curl_easy *data, bool *protocol_done)
{
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_printable_address`

```
/*
 * Curl_printable_address() stores a printable version of the 1st address
 * given in the 'ai' argument. The result will be stored in the buf that ...
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_rand`

```
        /* Fisher-Yates shuffle */
        if(Curl_rand(data, (unsigned char *)rnd, rnd_size) == CURLE_OK) {
          struct Curl_addrinfo *swap_tmp;
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_resolv`

```
 *
 * Curl_resolv() checks initially and multi_runsingle() checks each time
 * it discovers the handle in the state WAITRESOLVE whether the hostname
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_resolv_check`

```
        /* First, check that we have not received the info by now */
        result = Curl_resolv_check(data, &dns);
        if(result) /* error detec...
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_resolv_getsock`

```

int Curl_resolv_getsock(struct Curl_easy *data,
                        curl_socket_t *socks)
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_resolv_timeout`

```
/*
 * Curl_resolv_timeout() is the same as Curl_resolv() but specifies a
 * timeout. This function might return immediately if we are using asynch
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_resolv_unlock`

```
 *
 * The returned data *MUST* be "unlocked" with Curl_resolv_unlock() after
 * use, or we will leak memory!
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_resolver_error`

```
/*
 * Curl_resolver_error() calls failf() with the appropriate message after a
 * resolve error
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_resolver_getsock`

```
#endif
  return Curl_resolver_getsock(data, socks);
#else
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_resolver_is_resolved`

```
#endif
  result = Curl_resolver_is_resolved(data, dns);
  if(*dns)
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_set_in_callback`

```
      int st;
      Curl_set_in_callback(data, true);
      st = data->set.resolver_start(
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_setup_conn`

```

  result = Curl_setup_conn(data, protocol_done);

```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_share_lock`

```
  if(data->share)
    Curl_share_lock(data, CURL_LOCK_DATA_DNS, CURL_LOCK_ACCESS_SINGLE);

```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_share_unlock`

```
  if(data->share)
    Curl_share_unlock(data, CURL_LOCK_DATA_DNS);
}
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_shuffle_addr`

```

UNITTEST CURLcode Curl_shuffle_addr(struct Curl_easy *data,
                                    struct Curl_addrinfo **addr);
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_str2addr`

```

        ai = Curl_str2addr(address, port);
        if(!ai) {
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_str_key_compare`

```
{
  Curl_hash_init(hash, size, Curl_hash_str, Curl_str_key_compare,
                 freednsentry);
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_strntolower`

```
  /* store and lower case the name */
  Curl_strntolower(ptr, name, len);
  return msnprintf(&ptr[len], 7, ":%u", port) + len;
```

[↑ Back to docs](hostip_c_docs.md)

### `Curl_timediff`

```
    /* there was an alarm() set before us, now put it back */
    timediff_t elapsed_secs = Curl_timediff(Curl_now(),
                                ...
```

[↑ Back to docs](hostip_c_docs.md)

### `ca6`

```
  struct Curl_addrinfo *ca;
  struct Curl_addrinfo *ca6;
  const size_t ss_size = sizeof(struct sockaddr_in);
```

[↑ Back to docs](hostip_c_docs.md)

### `cache`

```
/*
 * Create a hostcache id string for the provided host + port, to be used by
 * the DNS caching. Without alloc. Return length of the id string.
```

[↑ Back to docs](hostip_c_docs.md)

### `cache_timeout`

```
  time_t oldest; /* oldest time in cache not pruned. */
  int cache_timeout;
};
```

[↑ Back to docs](hostip_c_docs.md)

### `cached`

```
/*
 * Curl_resolv_unlock() unlocks the given cached DNS entry. When this has been
 * made, the struct may be destroyed due to pruning. It is important...
```

[↑ Back to docs](hostip_c_docs.md)

### `caching`

```
 * Create a hostcache id string for the provided host + port, to be used by
 * the DNS caching. Without alloc. Return length of the id string.
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `call`

```
/*
 * This function is set as a callback to be called for every entry in the DNS
 * cache when we want to prune old unused entries.
```

[↑ Back to docs](hostip_c_docs.md)

### `callback`

```
/*
 * This function is set as a callback to be called for every entry in the DNS
 * cache when we want to prune old unused entries.
```

[↑ Back to docs](hostip_c_docs.md)

### `called`

```
/*
 * This function is set as a callback to be called for every entry in the DNS
 * cache when we want to prune old unused entries.
```

[↑ Back to docs](hostip_c_docs.md)

### `calling`

```
 *
 * When calling Curl_resolv() has resulted in a response with a returned
 * address, we call this function to store the information in the dns
```

[↑ Back to docs](hostip_c_docs.md)

### `calloc`

```
  /* Create a new cache entry */
  dns = calloc(1, sizeof(struct Curl_dns_entry) + hostlen);
  if(!dns) {
```

[↑ Back to docs](hostip_c_docs.md)

### `calls`

```
    /* alarm() makes a signal get sent when the timeout fires off, and that
       will abort system calls */
    prev_alarm = alarm(curlx_sltoui(time...
```

[↑ Back to docs](hostip_c_docs.md)

### `can`

```
  defined(GLOBAL_INIT_IS_THREADSAFE)
/* alarm-based timeouts can only be used with all the dependencies satisfied */
#define USE_ALARM_TIMEOUT
```

[↑ Back to docs](hostip_c_docs.md)

### `cannot`

```
  if(!data->dns.hostcache)
    /* NULL hostcache means we cannot do it */
    return;
```

[↑ Back to docs](hostip_c_docs.md)

### `case`

```
#include "warnless.h"
#include "strcase.h"
#include "easy_lock.h"
```

[↑ Back to docs](hostip_c_docs.md)

### `catch`

```
    /*************************************************************
     * Set signal handler to catch SIGALRM
     * Store the old value to be able to...
```

[↑ Back to docs](hostip_c_docs.md)

### `cause`

```
 * This signal handler jumps back into the main libcurl code and continues
 * execution. This effectively causes the remainder of the application to r...
```

[↑ Back to docs](hostip_c_docs.md)

### `causes`

```
 * This signal handler jumps back into the main libcurl code and continues
 * execution. This effectively causes the remainder of the application to r...
```

[↑ Back to docs](hostip_c_docs.md)

### `char`

```
 */
void Curl_printable_address(const struct Curl_addrinfo *ai, char *buf,
                            size_t bufsize)
```

[↑ Back to docs](hostip_c_docs.md)

### `check`

```

  /* No entry found in cache, check if we might have a wildcard entry */
  if(!dns && data->state.wildcard_resolve) {
```

[↑ Back to docs](hostip_c_docs.md)

### `checks`

```
 *
 * Curl_resolv() checks initially and multi_runsingle() checks each time
 * it discovers the handle in the state WAITRESOLVE whether the hostname
```

[↑ Back to docs](hostip_c_docs.md)

### `circuits`

```
 * has already been resolved and the address has already been stored in
 * the DNS cache. This short circuits waiting for a lot of pending
 * lookups ...
```

[↑ Back to docs](hostip_c_docs.md)

### `clean`

```

  Curl_hash_clean_with_criterium(hostcache,
                                 (void *) &user,
```

[↑ Back to docs](hostip_c_docs.md)

### `clean_up`

```
    rc = CURLRESOLV_ERROR;
    goto clean_up;
  }
```

[↑ Back to docs](hostip_c_docs.md)

### `clear`

```

  /* memset to clear the sa.sin_zero field */
  memset(&sa, 0, sizeof(sa));
```

[↑ Back to docs](hostip_c_docs.md)

### `close`

```
      ipv6_works = 1;
      sclose(s);
    }
```

[↑ Back to docs](hostip_c_docs.md)

### `code`

```

UNITTEST CURLcode Curl_shuffle_addr(struct Curl_easy *data,
                                    struct Curl_addrinfo **addr);
```

[↑ Back to docs](hostip_c_docs.md)

### `codes`

```
 * is provided). This function might return immediately if we are using asynch
 * resolves. See the return codes.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `colon`

```

#define MAX_HOSTCACHE_LEN (255 + 7) /* max FQDN + colon + port number + zero */

```

[↑ Back to docs](hostip_c_docs.md)

### `come`

```
  if(data) {
    /* the nature of most system is that IPv6 status does not come and go
       during a program's lifetime so we only probe the first t...
```

[↑ Back to docs](hostip_c_docs.md)

### `coming`

```
  if(sigsetjmp(curl_jmpenv, 1)) {
    /* this is coming from a siglongjmp() after an alarm signal */
    failf(data, "name lookup timed out");
```

[↑ Back to docs](hostip_c_docs.md)

### `config`

```
 * The hostip.h is the united header file for all this. It defines the
 * CURLRES_* defines based on the config*.h and curl_setup.h defines.
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `conn`

```
  /* See if the returned entry matches the required resolve mode */
  if(dns && data->conn->ip_version != CURL_IPRESOLVE_WHATEVER) {
    int pf = PF_I...
```

[↑ Back to docs](hostip_c_docs.md)

### `connectdata`

```
  enum resolve_t rc = CURLRESOLV_ERROR; /* default to failure */
  struct connectdata *conn = data->conn;
  /* We should intentionally error and not r...
```

[↑ Back to docs](hostip_c_docs.md)

### `const`

```
 */
void Curl_printable_address(const struct Curl_addrinfo *ai, char *buf,
                            size_t bufsize)
```

[↑ Back to docs](hostip_c_docs.md)

### `continue`

```
/*
 * This signal handler jumps back into the main libcurl code and continues
 * execution. This effectively causes the remainder of the application t...
```

[↑ Back to docs](hostip_c_docs.md)

### `continues`

```
/*
 * This signal handler jumps back into the main libcurl code and continues
 * execution. This effectively causes the remainder of the application t...
```

[↑ Back to docs](hostip_c_docs.md)

### `conversion`

```
 *
 * If the conversion fails, the target buffer is empty.
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `correct`

```
         1. old entry may have different addresses.
         2. even if entry with correct addresses is already in the cache,
            but if it is...
```

[↑ Back to docs](hostip_c_docs.md)

### `could`

```
 * execution. This effectively causes the remainder of the application to run
 * within a signal handler which is nonportable and could lead to proble...
```

[↑ Back to docs](hostip_c_docs.md)

### `counted`

```

    /* the alarm period is counted in even number of seconds */
    unsigned long alarm_set = (unsigned long)(prev_alarm - elapsed_secs);
```

[↑ Back to docs](hostip_c_docs.md)

### `counter`

```
 *
 * The cache entry we return will get its 'inuse' counter increased when this
 * function is used. You MUST call Curl_resolv_unlock() later (when y...
```

[↑ Back to docs](hostip_c_docs.md)

### `course`

```
 *
 * This _can_ be called with 'data' == NULL but then of course no locking
 * can be done!
```

[↑ Back to docs](hostip_c_docs.md)

### `create_hostcache_id`

```
static size_t
create_hostcache_id(const char *name,
                    size_t nlen, /* 0 or actual name length */
```

[↑ Back to docs](hostip_c_docs.md)

### `created`

```
    timediff_t elapsed_secs = Curl_timediff(Curl_now(),
                                            data->conn->created) / 1000;

```

[↑ Back to docs](hostip_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `curl_jmpenv`

```
   is not thread-safe stuff. */
static sigjmp_buf curl_jmpenv;
static curl_simple_lock curl_jmpenv_lock;
```

[↑ Back to docs](hostip_c_docs.md)

### `curl_jmpenv_lock`

```
static sigjmp_buf curl_jmpenv;
static curl_simple_lock curl_jmpenv_lock;
#endif
```

[↑ Back to docs](hostip_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](hostip_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](hostip_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](hostip_c_docs.md)

### `curl_simple_lock`

```
static sigjmp_buf curl_jmpenv;
static curl_simple_lock curl_jmpenv_lock;
#endif
```

[↑ Back to docs](hostip_c_docs.md)

### `curl_simple_lock_lock`

```
     before we invoke Curl_resolv() (and thus use "volatile"). */
  curl_simple_lock_lock(&curl_jmpenv_lock);

```

[↑ Back to docs](hostip_c_docs.md)

### `curl_simple_lock_unlock`

```

  curl_simple_lock_unlock(&curl_jmpenv_lock);

```

[↑ Back to docs](hostip_c_docs.md)

### `curl_slist`

```
{
  struct curl_slist *hostp;
  char *host_end;
```

[↑ Back to docs](hostip_c_docs.md)

### `curl_socket_t`

```
    /* probe to see if we have a working IPv6 stack */
    curl_socket_t s = socket(PF_INET6, SOCK_DGRAM, 0);
    if(s == CURL_SOCKET_BAD)
```

[↑ Back to docs](hostip_c_docs.md)

### `curl_socklen_t`

```
  ca->ai_protocol  = IPPROTO_TCP;
  ca->ai_addrlen   = (curl_socklen_t)ss_size;
  ca->ai_next      = NULL;
```

[↑ Back to docs](hostip_c_docs.md)

### `curl_strequal`

```
  if(hostname_len >= 7 &&
     (curl_strequal(&hostname[hostname_len - 6], ".onion") ||
      curl_strequal(&hostname[hostname_len - 7], ".onion."))) ...
```

[↑ Back to docs](hostip_c_docs.md)

### `curlx_sltoui`

```
       will abort system calls */
    prev_alarm = alarm(curlx_sltoui(timeout/1000L));
  }
```

[↑ Back to docs](hostip_c_docs.md)


## D

### `DEBUGASSERT`

```
{
  DEBUGASSERT(bufsize);
  buf[0] = 0;
```

[↑ Back to docs](hostip_c_docs.md)

### `DEFINES`

```
 *
 * The main COMPILE-TIME DEFINES to keep in mind when reading the host*.c
 * source file are these:
```

[↑ Back to docs](hostip_c_docs.md)

### `DNS`

```

#define MAX_DNS_CACHE_SIZE 29999

```

[↑ Back to docs](hostip_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `Default`

```

  /* Default is no wildcard found */
  data->state.wildcard_resolve = false;
```

[↑ Back to docs](hostip_c_docs.md)

### `DoH`

```
  if(data->conn->bits.doh)
    /* nothing to wait for during DoH resolve, those handles have their own
       sockets */
```

[↑ Back to docs](hostip_c_docs.md)

### `Done`

```
  if(dns && (data->set.dns_cache_timeout != -1)) {
    /* See whether the returned entry is stale. Done before we release lock */
    struct hostcache...
```

[↑ Back to docs](hostip_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `data`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](hostip_c_docs.md)

### `datap`

```
static int
hostcache_timestamp_remove(void *datap, void *hc)
{
```

[↑ Back to docs](hostip_c_docs.md)

### `deactivate`

```
  if(!prev_alarm)
    /* deactivate a possibly active alarm before uninstalling the handler */
    alarm(0);
```

[↑ Back to docs](hostip_c_docs.md)

### `deallocation`

```
      infof(data, "Hostname in DNS cache was stale, zapped");
      dns = NULL; /* the memory deallocation is being handled by the hash */
      Curl_...
```

[↑ Back to docs](hostip_c_docs.md)

### `dealt`

```
  }
  data->state.resolve = NULL; /* dealt with now */

```

[↑ Back to docs](hostip_c_docs.md)

### `declared`

```
 *
 * Not declared static only to make it easy to use in a unit test!
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `decrease`

```
 * function is used. You MUST call Curl_resolv_unlock() later (when you are
 * done using this struct) to decrease the counter again.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `default`

```
#endif
  default:
    break;
```

[↑ Back to docs](hostip_c_docs.md)

### `defaults`

```
#ifdef SA_RESTART
    /* HPUX does not have SA_RESTART but defaults to that behavior! */
    sigact.sa_flags &= ~SA_RESTART;
```

[↑ Back to docs](hostip_c_docs.md)

### `define`

```

#if defined(CURLRES_SYNCH) &&                   \
  defined(HAVE_ALARM) &&                        \
```

[↑ Back to docs](hostip_c_docs.md)

### `defined`

```

#if defined(CURLRES_SYNCH) &&                   \
  defined(HAVE_ALARM) &&                        \
```

[↑ Back to docs](hostip_c_docs.md)

### `defines`

```

 * The hostip.h is the united header file for all this. It defines the
 * CURLRES_* defines based on the config*.h and curl_setup.h defines.
```

[↑ Back to docs](hostip_c_docs.md)

### `delete`

```
      dns = NULL; /* the memory deallocation is being handled by the hash */
      Curl_hash_delete(data->dns.hostcache, entry_id, entry_len + 1);
   ...
```

[↑ Back to docs](hostip_c_docs.md)

### `dependencies`

```
  defined(GLOBAL_INIT_IS_THREADSAFE)
/* alarm-based timeouts can only be used with all the dependencies satisfied */
#define USE_ALARM_TIMEOUT
```

[↑ Back to docs](hostip_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip_c_docs.md)

### `destroyed`

```
 * Curl_resolv_unlock() unlocks the given cached DNS entry. When this has been
 * made, the struct may be destroyed due to pruning. It is important th...
```

[↑ Back to docs](hostip_c_docs.md)

### `detected`

```
        result = Curl_resolv_check(data, &dns);
        if(result) /* error detected */
          return CURLRESOLV_ERROR;
```

[↑ Back to docs](hostip_c_docs.md)

### `did`

```

      /* delete entry, ignore if it did not exist */
      Curl_hash_delete(data->dns.hostcache, entry_id, entry_len + 1);
```

[↑ Back to docs](hostip_c_docs.md)

### `different`

```
 * the DNS cache. This short circuits waiting for a lot of pending
 * lookups for the same hostname requested by different handles.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `disabled`

```
 * If built with a synchronous resolver and use of signals is not
 * disabled by the application, then a nonzero timeout will cause a
 * timeout after...
```

[↑ Back to docs](hostip_c_docs.md)

### `discarded`

```
      if(dns) {
        infof(data, "RESOLVE %.*s:%d - old addresses discarded",
              (int)hlen, host_begin, port);
```

[↑ Back to docs](hostip_c_docs.md)

### `disconnects`

```

   Note: this function disconnects and frees the conn data in case of
   resolve failure */
```

[↑ Back to docs](hostip_c_docs.md)

### `discovers`

```
 * Curl_resolv() checks initially and multi_runsingle() checks each time
 * it discovers the handle in the state WAITRESOLVE whether the hostname
 * h...
```

[↑ Back to docs](hostip_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip_c_docs.md)

### `dns`

```

static void freednsentry(void *freethis);

```

[↑ Back to docs](hostip_c_docs.md)

### `dns2`

```
  struct Curl_dns_entry *dns;
  struct Curl_dns_entry *dns2;

```

[↑ Back to docs](hostip_c_docs.md)

### `dns_cache_timeout`

```
  /* the timeout may be set -1 (forever) */
  int timeout = data->set.dns_cache_timeout;

```

[↑ Back to docs](hostip_c_docs.md)

### `dns_entry`

```
static void show_resolve_info(struct Curl_easy *data,
                              struct Curl_dns_entry *dns);
#else
```

[↑ Back to docs](hostip_c_docs.md)

### `dns_shuffle_addresses`

```
  /* shuffle addresses if requested */
  if(data->set.dns_shuffle_addresses) {
    CURLcode result = Curl_shuffle_addr(data, &addr);
```

[↑ Back to docs](hostip_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `does`

```
    if(!found) {
      infof(data, "Hostname in DNS cache does not have needed family, zapped");
      dns = NULL; /* the memory deallocation is being...
```

[↑ Back to docs](hostip_c_docs.md)

### `doh`

```
#include "multiif.h"
#include "doh.h"
#include "warnless.h"
```

[↑ Back to docs](hostip_c_docs.md)

### `done`

```
 * CURLRES_THREADED - is defined if libcurl is built to run under (native)
 * Windows, and then the name resolve will be done in a new thread, and the...
```

[↑ Back to docs](hostip_c_docs.md)

### `dotted`

```
    if(Curl_inet_pton(AF_INET, hostname, &in) > 0) {
      /* This is a dotted IP address 123.123.123.123-style */
      addr = Curl_ip2addr(AF_INET, ...
```

[↑ Back to docs](hostip_c_docs.md)

### `drops`

```
/*
 * File-internal: release cache dns entry reference, free if inuse drops to 0
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `due`

```
 * Curl_resolv_unlock() unlocks the given cached DNS entry. When this has been
 * made, the struct may be destroyed due to pruning. It is important th...
```

[↑ Back to docs](hostip_c_docs.md)

### `during`

```
    /* the nature of most system is that IPv6 status does not come and go
       during a program's lifetime so we only probe the first time and then ...
```

[↑ Back to docs](hostip_c_docs.md)

### `dynbuf`

```
#ifdef CURLRES_IPV6
  struct dynbuf out[2];
#else
```

[↑ Back to docs](hostip_c_docs.md)


## E

### `each`

```
 *
 * Curl_resolv() checks initially and multi_runsingle() checks each time
 * it discovers the handle in the state WAITRESOLVE whether the hostname
```

[↑ Back to docs](hostip_c_docs.md)

### `easy`

```
#include "strcase.h"
#include "easy_lock.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](hostip_c_docs.md)

### `easy_lock`

```
#include "strcase.h"
#include "easy_lock.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](hostip_c_docs.md)

### `echconfiglist`

```
        free(dns->hinfo->ipv4hints);
      if(dns->hinfo->echconfiglist)
        free(dns->hinfo->echconfiglist);
```

[↑ Back to docs](hostip_c_docs.md)

### `effectively`

```
 * This signal handler jumps back into the main libcurl code and continues
 * execution. This effectively causes the remainder of the application to r...
```

[↑ Back to docs](hostip_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `elapsed_secs`

```
    /* there was an alarm() set before us, now put it back */
    timediff_t elapsed_secs = Curl_timediff(Curl_now(),
                                ...
```

[↑ Back to docs](hostip_c_docs.md)

### `else`

```
                              struct Curl_dns_entry *dns);
#else
#define show_resolve_info(x,y) Curl_nop_stmt
```

[↑ Back to docs](hostip_c_docs.md)

### `empty`

```
 *
 * If the conversion fails, the target buffer is empty.
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `enabled`

```
 * that. The host may not be able to resolve IPv6, but we do not really have to
 * take that into account. Hosts that are not IPv6-enabled have CURLRE...
```

[↑ Back to docs](hostip_c_docs.md)

### `end_ptr`

```
      int port = 0;
      char *end_ptr;
      bool permanent = TRUE;
```

[↑ Back to docs](hostip_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETINET_IN6_H
```

[↑ Back to docs](hostip_c_docs.md)

### `entries`

```
 * This function is set as a callback to be called for every entry in the DNS
 * cache when we want to prune old unused entries.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `entry`

```

static void freednsentry(void *freethis);

```

[↑ Back to docs](hostip_c_docs.md)

### `entry_id`

```
  struct Curl_dns_entry *dns = NULL;
  char entry_id[MAX_HOSTCACHE_LEN];

```

[↑ Back to docs](hostip_c_docs.md)

### `entry_len`

```
  /* Create an entry id, based upon the hostname and port */
  size_t entry_len = create_hostcache_id(hostname, 0, port,
                             ...
```

[↑ Back to docs](hostip_c_docs.md)

### `enum`

```

enum resolve_t Curl_resolv(struct Curl_easy *data,
                           const char *hostname,
```

[↑ Back to docs](hostip_c_docs.md)

### `err`

```
 *
 * CURLRESOLV_ERROR   (-1) = error, no pointer
 * CURLRESOLV_RESOLVED (0) = OK, pointer provided
```

[↑ Back to docs](hostip_c_docs.md)

### `error`

```
 *
 * CURLRESOLV_ERROR   (-1) = error, no pointer
 * CURLRESOLV_RESOLVED (0) = OK, pointer provided
```

[↑ Back to docs](hostip_c_docs.md)

### `etc`

```
/* lookup address, returns entry if found and not stale */
static struct Curl_dns_entry *fetch_addr(struct Curl_easy *data,
                          ...
```

[↑ Back to docs](hostip_c_docs.md)

### `even`

```

    /* the alarm period is counted in even number of seconds */
    unsigned long alarm_set = (unsigned long)(prev_alarm - elapsed_secs);
```

[↑ Back to docs](hostip_c_docs.md)

### `every`

```
/*
 * This function is set as a callback to be called for every entry in the DNS
 * cache when we want to prune old unused entries.
```

[↑ Back to docs](hostip_c_docs.md)

### `execution`

```
 * This signal handler jumps back into the main libcurl code and continues
 * execution. This effectively causes the remainder of the application to r...
```

[↑ Back to docs](hostip_c_docs.md)

### `exist`

```

      /* delete entry, ignore if it did not exist */
      Curl_hash_delete(data->dns.hostcache, entry_id, entry_len + 1);
```

[↑ Back to docs](hostip_c_docs.md)

### `existing`

```
         3. when adding a non-permanent entry, we want it to remove and
            replace an existing permanent entry.
         4. when adding a non...
```

[↑ Back to docs](hostip_c_docs.md)

### `expire`

```
 *
 * CURLRESOLV_TIMEDOUT(-2) = warning, time too short or previous alarm expired
 * CURLRESOLV_ERROR   (-1) = error, no pointer
```

[↑ Back to docs](hostip_c_docs.md)

### `expired`

```
 *
 * CURLRESOLV_TIMEDOUT(-2) = warning, time too short or previous alarm expired
 * CURLRESOLV_ERROR   (-1) = error, no pointer
```

[↑ Back to docs](hostip_c_docs.md)

### `explained`

```
/*
 * hostip.c explained
 * ==================
```

[↑ Back to docs](hostip_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip_c_docs.md)


## F

### `FALSE`

```
  }
  return FALSE;
}
```

[↑ Back to docs](hostip_c_docs.md)

### `FQDN`

```

#define MAX_HOSTCACHE_LEN (255 + 7) /* max FQDN + colon + port number + zero */

```

[↑ Back to docs](hostip_c_docs.md)

### `File`

```
/*
 * File-internal: release cache dns entry reference, free if inuse drops to 0
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `First`

```
#ifndef USE_RESOLVE_ON_IPS
    /* First check if this is an IPv4 address string */
    if(Curl_inet_pton(AF_INET, hostname, &in) > 0) {
```

[↑ Back to docs](hostip_c_docs.md)

### `Fisher`

```
      if(rnd) {
        /* Fisher-Yates shuffle */
        if(Curl_rand(data, (unsigned char *)rnd, rnd_size) == CURLE_OK) {
```

[↑ Back to docs](hostip_c_docs.md)

### `fail`

```
 *
 * If the conversion fails, the target buffer is empty.
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `failed`

```
 *
 * Returns the Curl_dns_entry entry pointer or NULL if the storage failed.
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `failf`

```
      curl_strequal(&hostname[hostname_len - 7], ".onion."))) {
    failf(data, "Not resolving .onion address (RFC 7686)");
    return CURLRESOLV_ERRO...
```

[↑ Back to docs](hostip_c_docs.md)

### `fails`

```
 *
 * If the conversion fails, the target buffer is empty.
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `failure`

```
  CURLcode result;
  enum resolve_t rc = CURLRESOLV_ERROR; /* default to failure */
  struct connectdata *conn = data->conn;
```

[↑ Back to docs](hostip_c_docs.md)

### `false`

```
    int pf = PF_INET;
    bool found = false;
    struct Curl_addrinfo *addr = dns->addr;
```

[↑ Back to docs](hostip_c_docs.md)

### `family`

```
 *
 * CURLRES_IPV6 - this host has getaddrinfo() and family, and thus we use
 * that. The host may not be able to resolve IPv6, but we do not really h...
```

[↑ Back to docs](hostip_c_docs.md)

### `fast`

```
       during a program's lifetime so we only probe the first time and then we
       have the info kept for fast reuse */
    DEBUGASSERT(data);
```

[↑ Back to docs](hostip_c_docs.md)

### `fetch_addr`

```
/* lookup address, returns entry if found and not stale */
static struct Curl_dns_entry *fetch_addr(struct Curl_easy *data,
                          ...
```

[↑ Back to docs](hostip_c_docs.md)

### `fetches`

```
/*
 * Curl_fetch_addr() fetches a 'Curl_dns_entry' already in the DNS cache.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `field`

```

  /* memset to clear the sa.sin_zero field */
  memset(&sa, 0, sizeof(sa));
```

[↑ Back to docs](hostip_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip_c_docs.md)

### `files`

```
#include "easy_lock.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](hostip_c_docs.md)

### `fire`

```

    /* alarm() makes a signal get sent when the timeout fires off, and that
       will abort system calls */
```

[↑ Back to docs](hostip_c_docs.md)

### `fired`

```
      rc = CURLRESOLV_TIMEDOUT;
      failf(data, "Previous alarm fired off");
    }
```

[↑ Back to docs](hostip_c_docs.md)

### `fires`

```

    /* alarm() makes a signal get sent when the timeout fires off, and that
       will abort system calls */
```

[↑ Back to docs](hostip_c_docs.md)

### `first`

```

  dns->inuse = 1;   /* the cache has the first reference */
  dns->addr = addr; /* this is the address(es) */
```

[↑ Back to docs](hostip_c_docs.md)

### `fits`

```
    if(oldest < INT_MAX)
      timeout = (int)oldest; /* we know it fits */
    else
```

[↑ Back to docs](hostip_c_docs.md)

### `flen`

```
                    size_t nlen, /* 0 or actual name length */
                    int port, char *ptr, size_t buflen)
{
```

[↑ Back to docs](hostip_c_docs.md)

### `for`

```
 *
 * CURLRES_ARES - is defined if libcurl is built to use c-ares for
 * asynchronous name resolves. This can be Windows or *nix.
```

[↑ Back to docs](hostip_c_docs.md)

### `forever`

```
  time_t now;
  /* the timeout may be set -1 (forever) */
  int timeout = data->set.dns_cache_timeout;
```

[↑ Back to docs](hostip_c_docs.md)

### `found`

```

/* lookup address, returns entry if found and not stale */
static struct Curl_dns_entry *fetch_addr(struct Curl_easy *data,
```

[↑ Back to docs](hostip_c_docs.md)

### `free`

```

static void freednsentry(void *freethis);

```

[↑ Back to docs](hostip_c_docs.md)

### `freednsentry`

```

static void freednsentry(void *freethis);

```

[↑ Back to docs](hostip_c_docs.md)

### `frees`

```

   Note: this function disconnects and frees the conn data in case of
   resolve failure */
```

[↑ Back to docs](hostip_c_docs.md)

### `freethis`

```

static void freednsentry(void *freethis);

```

[↑ Back to docs](hostip_c_docs.md)

### `fresh`

```
            replace an existing permanent entry.
         4. when adding a non-permanent entry, we want it to get a "fresh"
            timeout that s...
```

[↑ Back to docs](hostip_c_docs.md)

### `from`

```
  do {
    /* Remove outdated and unused entries from the hostcache */
    time_t oldest = hostcache_prune(data->dns.hostcache, timeout, now);
```

[↑ Back to docs](hostip_c_docs.md)

### `full`

```

/* return TRUE if 'part' is a case insensitive tail of 'full' */
static bool tailmatch(const char *full, const char *part)
```

[↑ Back to docs](hostip_c_docs.md)

### `function`

```
 *
 * hostip.c   - method-independent resolver functions and utility functions
 * hostasyn.c - functions for asynchronous name resolves
```

[↑ Back to docs](hostip_c_docs.md)

### `functions`

```
 *
 * hostip.c   - method-independent resolver functions and utility functions
 * hostasyn.c - functions for asynchronous name resolves
```

[↑ Back to docs](hostip_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hostip_c_docs.md)


## G

### `GETSOCK_BLANK`

```
       sockets */
    return GETSOCK_BLANK;
#endif
```

[↑ Back to docs](hostip_c_docs.md)

### `GLOBAL_INIT_IS_THREADSAFE`

```
  defined(HAVE_SIGSETJMP) &&                    \
  defined(GLOBAL_INIT_IS_THREADSAFE)
/* alarm-based timeouts can only be used with all the dependenc...
```

[↑ Back to docs](hostip_c_docs.md)

### `generate`

```
  /* This allows us to time-out from the name resolver, as the timeout
     will generate a signal and we will siglongjmp() from that here.
     This ...
```

[↑ Back to docs](hostip_c_docs.md)

### `get`

```
 *
 * CURLRES_IPV6 - this host has getaddrinfo() and family, and thus we use
 * that. The host may not be able to resolve IPv6, but we do not really h...
```

[↑ Back to docs](hostip_c_docs.md)

### `get_localhost`

```
/* return a static IPv6 ::1 for the name */
static struct Curl_addrinfo *get_localhost6(int port, const char *name)
{
```

[↑ Back to docs](hostip_c_docs.md)

### `get_localhost6`

```
/* return a static IPv6 ::1 for the name */
static struct Curl_addrinfo *get_localhost6(int port, const char *name)
{
```

[↑ Back to docs](hostip_c_docs.md)

### `getaddrinfo`

```
 *
 * CURLRES_IPV6 - this host has getaddrinfo() and family, and thus we use
 * that. The host may not be able to resolve IPv6, but we do not really h...
```

[↑ Back to docs](hostip_c_docs.md)

### `given`

```
 * Curl_printable_address() stores a printable version of the 1st address
 * given in the 'ai' argument. The result will be stored in the buf that is
...
```

[↑ Back to docs](hostip_c_docs.md)

### `global`

```
#ifdef USE_ALARM_TIMEOUT
/* Beware this is a global and unique instance. This is used to store the
   return address that we can jump back to from ins...
```

[↑ Back to docs](hostip_c_docs.md)

### `good`

```
        /* the response to our resolve call will come asynchronously at
           a later time, good or bad */
        /* First, check that we have n...
```

[↑ Back to docs](hostip_c_docs.md)

### `got`

```

      /* we got a response, store it in the cache */
      dns = Curl_cache_addr(data, addr, hostname, 0, port);
```

[↑ Back to docs](hostip_c_docs.md)

### `goto`

```
    rc = CURLRESOLV_ERROR;
    goto clean_up;
  }
```

[↑ Back to docs](hostip_c_docs.md)


## H

### `HAVE_ALARM`

```
#if defined(CURLRES_SYNCH) &&                   \
  defined(HAVE_ALARM) &&                        \
  defined(SIGALRM) &&                           \
```

[↑ Back to docs](hostip_c_docs.md)

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](hostip_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](hostip_c_docs.md)

### `HAVE_NETINET_IN6_H`

```
#endif
#ifdef HAVE_NETINET_IN6_H
#include <netinet/in6.h>
```

[↑ Back to docs](hostip_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](hostip_c_docs.md)

### `HAVE_SIGACTION`

```
#ifdef USE_ALARM_TIMEOUT
#ifdef HAVE_SIGACTION
  struct sigaction keep_sigact;   /* store the old struct here */
```

[↑ Back to docs](hostip_c_docs.md)

### `HAVE_SIGNAL`

```
#else
#ifdef HAVE_SIGNAL
  void (*keep_sigact)(int);       /* store the old handler here */
```

[↑ Back to docs](hostip_c_docs.md)

### `HAVE_SIGSETJMP`

```
  defined(SIGALRM) &&                           \
  defined(HAVE_SIGSETJMP) &&                    \
  defined(GLOBAL_INIT_IS_THREADSAFE)
```

[↑ Back to docs](hostip_c_docs.md)

### `HPUX`

```
#ifdef SA_RESTART
    /* HPUX does not have SA_RESTART but defaults to that behavior! */
    sigact.sa_flags &= ~SA_RESTART;
```

[↑ Back to docs](hostip_c_docs.md)

### `Host`

```
 * that. The host may not be able to resolve IPv6, but we do not really have to
 * take that into account. Hosts that are not IPv6-enabled have CURLRE...
```

[↑ Back to docs](hostip_c_docs.md)

### `Hostname`

```
    if(hostcache_timestamp_remove(&user, dns)) {
      infof(data, "Hostname in DNS cache was stale, zapped");
      dns = NULL; /* the memory dealloc...
```

[↑ Back to docs](hostip_c_docs.md)

### `Hosts`

```
 * that. The host may not be able to resolve IPv6, but we do not really have to
 * take that into account. Hosts that are not IPv6-enabled have CURLRE...
```

[↑ Back to docs](hostip_c_docs.md)

### `handle`

```
/* Beware this is a global and unique instance. This is used to store the
   return address that we can jump back to from inside a signal handler. Thi...
```

[↑ Back to docs](hostip_c_docs.md)

### `handled`

```
      infof(data, "Hostname in DNS cache was stale, zapped");
      dns = NULL; /* the memory deallocation is being handled by the hash */
      Curl_...
```

[↑ Back to docs](hostip_c_docs.md)

### `handler`

```
/* Beware this is a global and unique instance. This is used to store the
   return address that we can jump back to from inside a signal handler. Thi...
```

[↑ Back to docs](hostip_c_docs.md)

### `handles`

```
 * the DNS cache. This short circuits waiting for a lot of pending
 * lookups for the same hostname requested by different handles.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `has`

```
#include "hostip.h"
#include "hash.h"
#include "rand.h"
```

[↑ Back to docs](hostip_c_docs.md)

### `hash`

```
#include "hostip.h"
#include "hash.h"
#include "rand.h"
```

[↑ Back to docs](hostip_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `head`

```

 * The hostip.h is the united header file for all this. It defines the
 * CURLRES_* defines based on the config*.h and curl_setup.h defines.
```

[↑ Back to docs](hostip_c_docs.md)

### `header`

```

 * The hostip.h is the united header file for all this. It defines the
 * CURLRES_* defines based on the config*.h and curl_setup.h defines.
```

[↑ Back to docs](hostip_c_docs.md)

### `here`

```
#ifdef HAVE_SIGACTION
  struct sigaction keep_sigact;   /* store the old struct here */
  volatile bool keep_copysig = FALSE; /* whether old sigact ha...
```

[↑ Back to docs](hostip_c_docs.md)

### `hinfo`

```
#ifdef USE_HTTPSRR
    if(dns->hinfo) {
      if(dns->hinfo->target)
```

[↑ Back to docs](hostip_c_docs.md)

### `hlen`

```
      size_t entry_len;
      size_t hlen = 0;
      host_end = strchr(&hostp->data[1], ':');
```

[↑ Back to docs](hostip_c_docs.md)

### `host`

```
#include "sendf.h"
#include "hostip.h"
#include "hash.h"
```

[↑ Back to docs](hostip_c_docs.md)

### `host_begin`

```
      bool error = true;
      char *host_begin = hostp->data;
      size_t hlen = 0;
```

[↑ Back to docs](hostip_c_docs.md)

### `host_end`

```
  struct curl_slist *hostp;
  char *host_end;

```

[↑ Back to docs](hostip_c_docs.md)

### `host_or_proxy`

```
{
  const char *host_or_proxy;
  CURLcode result;
```

[↑ Back to docs](hostip_c_docs.md)

### `hostasyn`

```
 * hostip.c   - method-independent resolver functions and utility functions
 * hostasyn.c - functions for asynchronous name resolves
 * hostsyn.c  - f...
```

[↑ Back to docs](hostip_c_docs.md)

### `hostcache`

```
/*
 * Create a hostcache id string for the provided host + port, to be used by
 * the DNS caching. Without alloc. Return length of the id string.
```

[↑ Back to docs](hostip_c_docs.md)

### `hostcache_prune`

```

struct hostcache_prune_data {
  time_t now;
```

[↑ Back to docs](hostip_c_docs.md)

### `hostcache_prune_data`

```

struct hostcache_prune_data {
  time_t now;
```

[↑ Back to docs](hostip_c_docs.md)

### `hostcache_timestamp_remove`

```
static int
hostcache_timestamp_remove(void *datap, void *hc)
{
```

[↑ Back to docs](hostip_c_docs.md)

### `hostip`

```
#include "sendf.h"
#include "hostip.h"
#include "hash.h"
```

[↑ Back to docs](hostip_c_docs.md)

### `hostip4`

```
 * hostsyn.c  - functions for synchronous name resolves
 * hostip4.c  - IPv4 specific functions
 * hostip6.c  - IPv6 specific functions
```

[↑ Back to docs](hostip_c_docs.md)

### `hostip6`

```
 * hostip4.c  - IPv4 specific functions
 * hostip6.c  - IPv6 specific functions
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `hostlen`

```
                const char *hostname,
                size_t hostlen, /* length or zero */
                int port)
```

[↑ Back to docs](hostip_c_docs.md)

### `hostname`

```
static struct Curl_dns_entry *fetch_addr(struct Curl_easy *data,
                                         const char *hostname,
                      ...
```

[↑ Back to docs](hostip_c_docs.md)

### `hostname_len`

```
  /* We should intentionally error and not resolve .onion TLDs */
  size_t hostname_len = strlen(hostname);
  if(hostname_len >= 7 &&
```

[↑ Back to docs](hostip_c_docs.md)

### `hostp`

```
    dns->timestamp = 1;   /* zero indicates permanent CURLOPT_RESOLVE entry */
  dns->hostport = port;
  if(hostlen)
```

[↑ Back to docs](hostip_c_docs.md)

### `hostport`

```
    dns->timestamp = 1;   /* zero indicates permanent CURLOPT_RESOLVE entry */
  dns->hostport = port;
  if(hostlen)
```

[↑ Back to docs](hostip_c_docs.md)

### `hostsyn`

```
 * hostasyn.c - functions for asynchronous name resolves
 * hostsyn.c  - functions for synchronous name resolves
 * hostip4.c  - IPv4 specific functio...
```

[↑ Back to docs](hostip_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `htons`

```
  sa6.sin6_family = AF_INET6;
  sa6.sin6_port = htons(port16);
  sa6.sin6_flowinfo = 0;
```

[↑ Back to docs](hostip_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `httpproxy`

```
  struct connectdata *conn = data->conn;
  if(conn->bits.httpproxy) {
    host_or_proxy = "proxy";
```

[↑ Back to docs](hostip_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hostip_c_docs.md)


## I

### `INT_MAX`

```

    if(oldest < INT_MAX)
      timeout = (int)oldest; /* we know it fits */
```

[↑ Back to docs](hostip_c_docs.md)

### `IPPROTO_TCP`

```
  ca->ai_socktype  = SOCK_STREAM;
  ca->ai_protocol  = IPPROTO_TCP;
  ca->ai_addrlen   = (curl_socklen_t)ss_size;
```

[↑ Back to docs](hostip_c_docs.md)

### `IPV6_DEAD`

```
      bool works = Curl_ipv6works(NULL);
      data->multi->ipv6_up = works ? IPV6_WORKS : IPV6_DEAD;
    }
```

[↑ Back to docs](hostip_c_docs.md)

### `IPV6_UNKNOWN`

```
    DEBUGASSERT(data->multi);
    if(data->multi->ipv6_up == IPV6_UNKNOWN) {
      bool works = Curl_ipv6works(NULL);
```

[↑ Back to docs](hostip_c_docs.md)

### `IPV6_WORKS`

```
      bool works = Curl_ipv6works(NULL);
      data->multi->ipv6_up = works ? IPV6_WORKS : IPV6_DEAD;
    }
```

[↑ Back to docs](hostip_c_docs.md)

### `IPv4`

```
 * hostsyn.c  - functions for synchronous name resolves
 * hostip4.c  - IPv4 specific functions
 * hostip6.c  - IPv6 specific functions
```

[↑ Back to docs](hostip_c_docs.md)

### `IPv6`

```
 * CURLRES_IPV6 - this host has getaddrinfo() and family, and thus we use
 * that. The host may not be able to resolve IPv6, but we do not really have...
```

[↑ Back to docs](hostip_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `Ignore`

```
  if(data->set.no_signal)
    /* Ignore the timeout when signals are disabled */
    timeout = 0;
```

[↑ Back to docs](hostip_c_docs.md)

### `Ignoring`

```
        if(strchr(address, ':')) {
          infof(data, "Ignoring resolve address '%s', missing IPv6 support.",
                address);
```

[↑ Back to docs](hostip_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](hostip_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_VERBOSE_STRINGS
static void show_resolve_info(struct Curl_easy *data,
```

[↑ Back to docs](hostip_c_docs.md)

### `ignore`

```
 * timeout after the specified number of milliseconds. Otherwise, timeout
 * is ignored.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `ignored`

```
 * timeout after the specified number of milliseconds. Otherwise, timeout
 * is ignored.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `illegal`

```
        if(!ai) {
          infof(data, "Resolve address '%s' found illegal", address);
          goto err;
```

[↑ Back to docs](hostip_c_docs.md)

### `immediately`

```
 * a name and returns a pointer to the entry in the 'entry' argument (if one
 * is provided). This function might return immediately if we are using a...
```

[↑ Back to docs](hostip_c_docs.md)

### `implemented`

```
 *
 * The two asynchronous name resolver backends are implemented in:
 * asyn-ares.c   - functions for ares-using name resolves
```

[↑ Back to docs](hostip_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `important`

```
 * Curl_resolv_unlock() unlocks the given cached DNS entry. When this has been
 * made, the struct may be destroyed due to pruning. It is important th...
```

[↑ Back to docs](hostip_c_docs.md)

### `in`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip_c_docs.md)

### `in6`

```
#ifdef HAVE_NETINET_IN6_H
#include <netinet/in6.h>
#endif
```

[↑ Back to docs](hostip_c_docs.md)

### `in6_addr`

```
    const struct sockaddr_in6 *sa6 = (const void *)ai->ai_addr;
    const struct in6_addr *ipaddr6 = &sa6->sin6_addr;
    (void)Curl_inet_ntop(ai->ai_...
```

[↑ Back to docs](hostip_c_docs.md)

### `in_addr`

```
    const struct sockaddr_in *sa4 = (const void *)ai->ai_addr;
    const struct in_addr *ipaddr4 = &sa4->sin_addr;
    (void)Curl_inet_ntop(ai->ai_fam...
```

[↑ Back to docs](hostip_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hostip_c_docs.md)


## L

### `LONG_MAX`

```
  else
    timeout = (timeoutms > LONG_MAX) ? LONG_MAX : (long)timeoutms;

```

[↑ Back to docs](hostip_c_docs.md)

### `Library`

```
/*
 * Library-wide function for pruning the DNS cache. This function takes and
 * returns the appropriate locks.
```

[↑ Back to docs](hostip_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostip_c_docs.md)


## M

### `MAX_DNS_CACHE_SIZE`

```

#define MAX_DNS_CACHE_SIZE 29999

```

[↑ Back to docs](hostip_c_docs.md)

### `MAX_HOSTCACHE_LEN`

```

#define MAX_HOSTCACHE_LEN (255 + 7) /* max FQDN + colon + port number + zero */

```

[↑ Back to docs](hostip_c_docs.md)

### `MAX_IPADR_LEN`

```
       a->ai_family == PF_INET) {
      char buf[MAX_IPADR_LEN];
      struct dynbuf *d = &out[(a->ai_family != PF_INET)];
```

[↑ Back to docs](hostip_c_docs.md)

### `MUST`

```
 *
 * The returned data *MUST* be "unlocked" with Curl_resolv_unlock() after
 * use, or we will leak memory!
```

[↑ Back to docs](hostip_c_docs.md)

### `May`

```
 *
 * May be called with 'data' == NULL for global cache.
 */
```

[↑ Back to docs](hostip_c_docs.md)


## N

### `NULL`

```
  if(!data->dns.hostcache)
    /* NULL hostcache means we cannot do it */
    return;
```

[↑ Back to docs](hostip_c_docs.md)

### `Not`

```
 *
 * Not declared static only to make it easy to use in a unit test!
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `Note`

```

   Note: this function disconnects and frees the conn data in case of
   resolve failure */
```

[↑ Back to docs](hostip_c_docs.md)


## O

### `Otherwise`

```
 * disabled by the application, then a nonzero timeout will cause a
 * timeout after the specified number of milliseconds. Otherwise, timeout
 * is ig...
```

[↑ Back to docs](hostip_c_docs.md)


## P

### `PF_INET`

```
  if(dns && data->conn->ip_version != CURL_IPRESOLVE_WHATEVER) {
    int pf = PF_INET;
    bool found = false;
```

[↑ Back to docs](hostip_c_docs.md)

### `PF_INET6`

```

#ifdef PF_INET6
    if(data->conn->ip_version == CURL_IPRESOLVE_V6)
```

[↑ Back to docs](hostip_c_docs.md)

### `Perform`

```

  /* Perform the actual name resolution. This might be interrupted by an
   * alarm if it takes too long.
```

[↑ Back to docs](hostip_c_docs.md)

### `Previous`

```
      rc = CURLRESOLV_TIMEDOUT;
      failf(data, "Previous alarm fired off");
    }
```

[↑ Back to docs](hostip_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](hostip_c_docs.md)

### `Prune`

```
/*
 * Prune the DNS cache. This assumes that a lock has already been taken.
 * Returns the 'age' of the oldest still kept entry.
```

[↑ Back to docs](hostip_c_docs.md)


## R

### `RESOLVE`

```
  /* See if the returned entry matches the required resolve mode */
  if(dns && data->conn->ip_version != CURL_IPRESOLVE_WHATEVER) {
    int pf = PF_I...
```

[↑ Back to docs](hostip_c_docs.md)

### `RFC`

```
      curl_strequal(&hostname[hostname_len - 7], ".onion."))) {
    failf(data, "Not resolving .onion address (RFC 7686)");
    return CURLRESOLV_ERRO...
```

[↑ Back to docs](hostip_c_docs.md)

### `Remove`

```
  do {
    /* Remove outdated and unused entries from the hostcache */
    time_t oldest = hostcache_prune(data->dns.hostcache, timeout, now);
```

[↑ Back to docs](hostip_c_docs.md)

### `Resolve`

```
  if(!dns) {
    /* The entry was not in the cache. Resolve it to IP address */

```

[↑ Back to docs](hostip_c_docs.md)

### `Return`

```
 * Create a hostcache id string for the provided host + port, to be used by
 * the DNS caching. Without alloc. Return length of the id string.
 */
```

[↑ Back to docs](hostip_c_docs.md)

### `Returning`

```
 *
 * Returning non-zero means remove the entry, return 0 to keep it in the
 * cache.
```

[↑ Back to docs](hostip_c_docs.md)

### `Returns`

```
 * Prune the DNS cache. This assumes that a lock has already been taken.
 * Returns the 'age' of the oldest still kept entry.
 */
```

[↑ Back to docs](hostip_c_docs.md)


## S

### `SA_RESTART`

```
    sigact.sa_handler = alarmfunc;
#ifdef SA_RESTART
    /* HPUX does not have SA_RESTART but defaults to that behavior! */
```

[↑ Back to docs](hostip_c_docs.md)

### `SIGALRM`

```
  defined(HAVE_ALARM) &&                        \
  defined(SIGALRM) &&                           \
  defined(HAVE_SIGSETJMP) &&                    \
```

[↑ Back to docs](hostip_c_docs.md)

### `SOCK_DGRAM`

```
    /* probe to see if we have a working IPv6 stack */
    curl_socket_t s = socket(PF_INET6, SOCK_DGRAM, 0);
    if(s == CURL_SOCKET_BAD)
```

[↑ Back to docs](hostip_c_docs.md)

### `SOCK_STREAM`

```
  ca->ai_family    = AF_INET6;
  ca->ai_socktype  = SOCK_STREAM;
  ca->ai_protocol  = IPPROTO_TCP;
```

[↑ Back to docs](hostip_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `See`

```

  /* See if it is already in our dns cache */
  dns = Curl_hash_pick(data->dns.hostcache, entry_id, entry_len + 1);
```

[↑ Back to docs](hostip_c_docs.md)

### `Set`

```
    /*************************************************************
     * Set signal handler to catch SIGALRM
     * Store the old value to be able to...
```

[↑ Back to docs](hostip_c_docs.md)

### `Shuffling`

```
    struct Curl_addrinfo **nodes;
    infof(data, "Shuffling %i addresses", num_addrs);

```

[↑ Back to docs](hostip_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hostip_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `Store`

```

  /* Store the resolved data in our DNS cache. */
  dns2 = Curl_hash_add(data->dns.hostcache, entry_id, entry_len + 1,
```

[↑ Back to docs](hostip_c_docs.md)


## T

### `TIME`

```
/* alarm-based timeouts can only be used with all the dependencies satisfied */
#define USE_ALARM_TIMEOUT
#endif
```

[↑ Back to docs](hostip_c_docs.md)

### `TLDs`

```
  struct connectdata *conn = data->conn;
  /* We should intentionally error and not resolve .onion TLDs */
  size_t hostname_len = strlen(hostname);
```

[↑ Back to docs](hostip_c_docs.md)

### `TRUE`

```
    if(age >= prune->cache_timeout)
      return TRUE;
    if(age > prune->oldest)
```

[↑ Back to docs](hostip_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hostip_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hostip_c_docs.md)


## U

### `UNITTEST`

```

UNITTEST CURLcode Curl_shuffle_addr(struct Curl_easy *data,
                                    struct Curl_addrinfo **addr);
```

[↑ Back to docs](hostip_c_docs.md)

### `USE_ALARM_TIMEOUT`

```
/* alarm-based timeouts can only be used with all the dependencies satisfied */
#define USE_ALARM_TIMEOUT
#endif
```

[↑ Back to docs](hostip_c_docs.md)

### `USE_CURL_ASYNC`

```
      st = data->set.resolver_start(
#ifdef USE_CURL_ASYNC
        data->state.async.resolver,
```

[↑ Back to docs](hostip_c_docs.md)

### `USE_HTTPSRR`

```
    Curl_freeaddrinfo(dns->addr);
#ifdef USE_HTTPSRR
    if(dns->hinfo) {
```

[↑ Back to docs](hostip_c_docs.md)

### `USE_IPV6`

```
  }
#ifdef USE_IPV6
  case AF_INET6: {
```

[↑ Back to docs](hostip_c_docs.md)

### `USE_RESOLVE_ON_IPS`

```
    int respwait = 0;
#if !defined(CURL_DISABLE_DOH) || !defined(USE_RESOLVE_ON_IPS)
    struct in_addr in;
```

[↑ Back to docs](hostip_c_docs.md)

### `USHRT_MAX`

```
      tmp_port = strtoul(port_ptr, &end_ptr, 10);
      if(tmp_port > USHRT_MAX || end_ptr == port_ptr || *end_ptr != ':')
        goto err;
```

[↑ Back to docs](hostip_c_docs.md)


## W

### `WAITRESOLVE`

```
 * Curl_resolv() checks initially and multi_runsingle() checks each time
 * it discovers the handle in the state WAITRESOLVE whether the hostname
 * h...
```

[↑ Back to docs](hostip_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hostip_c_docs.md)

### `When`

```
 *
 * When calling Curl_resolv() has resulted in a response with a returned
 * address, we call this function to store the information in the dns
```

[↑ Back to docs](hostip_c_docs.md)

### `Wildcard`

```

      /* Wildcard hostname */
      if((hlen == 1) && (host_begin[0] == '*')) {
```

[↑ Back to docs](hostip_c_docs.md)

### `Windows`

```
 * CURLRES_ARES - is defined if libcurl is built to use c-ares for
 * asynchronous name resolves. This can be Windows or *nix.
 *
```

[↑ Back to docs](hostip_c_docs.md)

### `Without`

```
 * Create a hostcache id string for the provided host + port, to be used by
 * the DNS caching. Without alloc. Return length of the id string.
 */
```

[↑ Back to docs](hostip_c_docs.md)


## Y

### `Yates`

```
      if(rnd) {
        /* Fisher-Yates shuffle */
        if(Curl_rand(data, (unsigned char *)rnd, rnd_size) == CURLE_OK) {
```

[↑ Back to docs](hostip_c_docs.md)

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hostip_c_docs.md)


## _

### `_can_`

```
 *
 * This _can_ be called with 'data' == NULL but then of course no locking
 * can be done!
```

[↑ Back to docs](hostip_c_docs.md)

### `_now_`

```
         4. when adding a non-permanent entry, we want it to get a "fresh"
            timeout that starts _now_. */

```

[↑ Back to docs](hostip_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
