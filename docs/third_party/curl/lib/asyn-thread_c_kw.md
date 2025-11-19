# Keywords Index: asyn-thread.c

**Source:** `third_party/curl/lib/asyn-thread.c`
**Total Keywords:** 500

---


## A

### `ADDRINFOEXW_`

```
  OVERLAPPED overlapped;
  ADDRINFOEXW_ *res;
  HANDLE cancel_ev;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `AF_INET`

```
      /* settle family-specific sockaddr structure size.  */
      if(ai->ai_family == AF_INET)
        ss_size = sizeof(struct sockaddr_in);
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `AF_INET6`

```
#ifdef USE_IPV6
      else if(ai->ai_family == AF_INET6)
        ss_size = sizeof(struct sockaddr_in6);
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ARES`

```
 *
 * For builds without ARES, but with USE_IPV6, create a resolver thread
 * and wait on it.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `actual`

```
  tsd->port = port;
  /* Treat the request as done until the thread actually starts so any early
   * cleanup gets done properly.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `actually`

```
  tsd->port = port;
  /* Treat the request as done until the thread actually starts so any early
   * cleanup gets done properly.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `add`

```
                                const char *hostname, int port,
                                const struct addrinfo *hints);

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `address`

```
      size_t namelen = ai->ai_canonname ? wcslen(ai->ai_canonname) + 1 : 0;
      /* ignore elements with unsupported address family, */
      /* sett...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `addrinfo`

```
                                const char *hostname, int port,
                                const struct addrinfo *hints);

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ai_addr`

```
      /* ignore elements without required address info */
      if(!ai->ai_addr || !(ai->ai_addrlen > 0))
        continue;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ai_addrlen`

```
      /* ignore elements without required address info */
      if(!ai->ai_addr || !(ai->ai_addrlen > 0))
        continue;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ai_canonname`

```
    for(ai = res; ai != NULL; ai = ai->ai_next) {
      size_t namelen = ai->ai_canonname ? wcslen(ai->ai_canonname) + 1 : 0;
      /* ignore elements...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ai_family`

```
      /* settle family-specific sockaddr structure size.  */
      if(ai->ai_family == AF_INET)
        ss_size = sizeof(struct sockaddr_in);
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ai_flags`

```
      /* size, or padding might be different for each platform.    */
      ca->ai_flags     = ai->ai_flags;
      ca->ai_family    = ai->ai_family;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ai_next`

```

    for(ai = res; ai != NULL; ai = ai->ai_next) {
      size_t namelen = ai->ai_canonname ? wcslen(ai->ai_canonname) + 1 : 0;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ai_protocol`

```
      ca->ai_socktype  = ai->ai_socktype;
      ca->ai_protocol  = ai->ai_protocol;
      ca->ai_addrlen   = (curl_socklen_t)ss_size;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ai_socktype`

```
      ca->ai_family    = ai->ai_family;
      ca->ai_socktype  = ai->ai_socktype;
      ca->ai_protocol  = ai->ai_protocol;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `align`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wcast-align"
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `all`

```
 * Curl_resolver_global_init()
 * Called from curl_global_init() to initialize global resolver environment.
 * Does nothing here.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `always`

```
   * close one end of the socket pair (may be done in resolver thread);
   * the other end (for reading) is always closed in the parent thread.
   */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `any`

```
  tsd->port = port;
  /* Treat the request as done until the thread actually starts so any early
   * cleanup gets done properly.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `arg`

```
#endif
CURL_STDCALL getaddrinfo_thread(void *arg)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ascii`

```
        ca->ai_canonname = (void *)((char *)ca->ai_addr + ss_size);
        for(i = 0; i < namelen; ++i) /* convert wide string to ascii */
          ...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `asp`

```
  int err = ENOMEM;
  struct Curl_async *asp = &data->state.async;

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `async`

```

static void destroy_async_data(struct Curl_async *);

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `asynch`

```
  if(!data->state.async.dns && report)
    connclose(data->conn, "asynch resolve failed");

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `asynchronous`

```
  if(init_resolve_thread(data, hostname, port, NULL)) {
    *waitp = 1; /* expect asynchronous response */
    return NULL;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `avoid`

```
     * ensure CURLMOPT_SOCKETFUNCTION fires CURL_POLL_REMOVE
     * before the FD is invalidated to avoid EBADF on EPOLL_CTL_DEL
     */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `avoided`

```
 *
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
```

[↑ Back to docs](asyn-thread_c_docs.md)


## B

### `Back`

```
    else if(elapsed >= td->interval_end)
      /* Back-off exponentially if last interval expired  */
      td->poll_interval *= 2;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `backoff`

```
  else {
    /* poll for name lookup done with exponential backoff up to 250ms */
    /* should be fine even if this converts to 32-bit */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `because`

```

  /* Copying hostname string because original can be destroyed by parent
   * thread during gethostbyname execution.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `becomes`

```

      /* if the return list is empty, this becomes the first element */
      if(!cafirst)
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `been`

```
  result = Curl_addrinfo_callback(data, tsd->sock_error, tsd->res);
  /* The tsd->res structure has been copied to async.dns and perhaps the DNS
     ...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `before`

```
     * ensure CURLMOPT_SOCKETFUNCTION fires CURL_POLL_REMOVE
     * before the FD is invalidated to avoid EBADF on EPOLL_CTL_DEL
     */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `between`

```

/* Data for synchronization between resolver thread and its parent */
struct thread_sync_data {
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `bit`

```
    /* poll for name lookup done with exponential backoff up to 250ms */
    /* should be fine even if this converts to 32-bit */
    timediff_t elaps...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `blocking`

```
    /*
     * if the thread is still blocking in the resolve syscall, detach it and
     * let the thread do the cleanup...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `bogus`

```

      /* ignore elements with bogus address size */
      if((size_t)ai->ai_addrlen < ss_size)
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `bool`

```
/* This function is used to init a threaded resolve */
static bool init_resolve_thread(struct Curl_easy *data,
                                const c...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `break`

```
        error = EAI_MEMORY;
        break;
      }
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `buf`

```
#ifdef USE_EVENTFD
  const void *buf;
  const uint64_t val = 1;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `builds`

```
/***********************************************************************
 * Only for threaded name resolves builds
 **********************************...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `bytes`

```
static VOID WINAPI
query_complete(DWORD err, DWORD bytes, LPWSAOVERLAPPED overlapped)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)


## C

### `CONTAINING_RECORD`

```
  struct thread_sync_data *tsd =
    CONTAINING_RECORD(overlapped, struct thread_sync_data, w8.overlapped);
#ifdef __clang__
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CP_UTF8`

```
    /* calculate required length */
    int w_len = MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS, hostname,
                                    -...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURLE_COULDNT_RESOLVE_HOST`

```
 *
 * Returns CURLE_COULDNT_RESOLVE_HOST if the host was not resolved,
 * CURLE_OPERATION_TIMEDOUT if a time-out occurred, or other errors.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
  (void)servers;
  return CURLE_NOT_BUILT_IN;

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURLE_OK`

```
{
  return CURLE_OK;
}
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
 * Returns CURLE_COULDNT_RESOLVE_HOST if the host was not resolved,
 * CURLE_OPERATION_TIMEDOUT if a time-out occurred, or other errors.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!*resolver)
    return CURLE_OUT_OF_MEMORY;
  return CURLE_OK;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURLMOPT_SOCKETFUNCTION`

```
    /*
     * ensure CURLMOPT_SOCKETFUNCTION fires CURL_POLL_REMOVE
     * before the FD is invalidated to avoid EBADF on EPOLL_CTL_DEL
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURLRES_IPV6`

```

#ifdef CURLRES_IPV6
  if((data->conn->ip_version != CURL_IPRESOLVE_V4) && Curl_ipv6works(data)) {
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURLRES_THREADED`

```
 **********************************************************************/
#ifdef CURLRES_THREADED

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURL_ASYNC_SUCCESS`

```
#endif
  tsd->sock_error = CURL_ASYNC_SUCCESS;

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURL_DISABLE_SOCKETPAIR`

```
                            duplicate */
#ifndef CURL_DISABLE_SOCKETPAIR
  struct Curl_easy *data;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURL_IPRESOLVE_V4`

```
#ifdef CURLRES_IPV6
  if((data->conn->ip_version != CURL_IPRESOLVE_V4) && Curl_ipv6works(data)) {
    /* The stack seems to be IPv6-enabled */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURL_IPRESOLVE_V6`

```
    /* The stack seems to be IPv6-enabled */
    if(data->conn->ip_version == CURL_IPRESOLVE_V6)
      pf = PF_INET6;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURL_POLL_REMOVE`

```
    /*
     * ensure CURLMOPT_SOCKETFUNCTION fires CURL_POLL_REMOVE
     * before the FD is invalidated to avoid EBADF on EPOLL_CTL_DEL
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURL_SOCKET_BAD`

```
   */
  if(tsd->sock_pair[1] != CURL_SOCKET_BAD) {
    wakeup_close(tsd->sock_pair[1]);
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURL_STDCALL`

```
#endif
CURL_STDCALL getaddrinfo_thread(void *arg)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURL_WINDOWS_APP`

```
static
#if defined(_WIN32_WCE) || defined(CURL_WINDOWS_APP)
DWORD
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_resolver_init(struct Curl_easy *easy, void **resolver)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Called`

```
 * Curl_resolver_global_init()
 * Called from curl_global_init() to initialize global resolver environment.
 * Does nothing here.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Cancel`

```
/*
 * Cancel all possibly still on-going resolves for this connection.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CloseHandle`

```
      if(td->complete_ev) {
        CloseHandle(td->complete_ev);
        td->complete_ev = NULL;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Copying`

```

  /* Copying hostname string because original can be destroyed by parent
   * thread during gethostbyname execution.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `CreateEvent`

```
        td->tsd.w8.hints.ai_socktype = hints->ai_socktype;
        td->complete_ev = CreateEvent(NULL, TRUE, FALSE, NULL);
        if(!td->complete_ev...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_FreeAddrInfoExW`

```
  if(tsd->w8.res) {
    Curl_FreeAddrInfoExW(tsd->w8.res);
    tsd->w8.res = NULL;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_GetAddrInfoExCancel`

```
      if(td->complete_ev) {
        Curl_GetAddrInfoExCancel(&td->tsd.w8.cancel_ev);
        WaitForSingleObject(td->complete_ev, INFINITE);
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_GetAddrInfoExW`

```
  if(Curl_isWindows8OrGreater && Curl_FreeAddrInfoExW &&
     Curl_GetAddrInfoExCancel && Curl_GetAddrInfoExW &&
     !Curl_win32_impersonating()) {
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_addrinfo`

```
  int sock_error;
  struct Curl_addrinfo *res;
#ifdef HAVE_GETADDRINFO
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_addrinfo_callback`

```

  result = Curl_addrinfo_callback(data, tsd->sock_error, tsd->res);
  /* The tsd->res structure has been copied to async.dns and perhaps the DNS
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_addrinfo_set_port`

```
  else {
    Curl_addrinfo_set_port(tsd->res, tsd->port);
  }
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_async`

```

static void destroy_async_data(struct Curl_async *);

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_close`

```
 * Curl_resolver_cleanup()
 * Called from curl_easy_cleanup() -> Curl_close() to cleanup resolver
 * URL-state specific environment ('resolver' member...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_dns_entry`

```
static CURLcode thread_wait_resolv(struct Curl_easy *data,
                                   struct Curl_dns_entry **entry,
                         ...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_easy`

```
 */
CURLcode Curl_resolver_init(struct Curl_easy *easy, void **resolver)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_expire`

```
    td->interval_end = elapsed + td->poll_interval;
    Curl_expire(data, td->poll_interval, EXPIRE_ASYNC_NAME);
  }
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_freeaddrinfo`

```
  if(tsd->res)
    Curl_freeaddrinfo(tsd->res);

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_getaddrinfo`

```

  rc = Curl_getaddrinfo_ex(tsd->hostname, service, &tsd->hints, &tsd->res);

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_getaddrinfo_ex`

```

  rc = Curl_getaddrinfo_ex(tsd->hostname, service, &tsd->hints, &tsd->res);

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_ipv4_resolve_r`

```

  tsd->res = Curl_ipv4_resolve_r(tsd->hostname, tsd->port);

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_ipv6works`

```
#ifdef CURLRES_IPV6
  if((data->conn->ip_version != CURL_IPRESOLVE_V4) && Curl_ipv6works(data)) {
    /* The stack seems to be IPv6-enabled */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_isWindows8OrGreater`

```
#ifdef _WIN32
  if(Curl_isWindows8OrGreater && Curl_FreeAddrInfoExW &&
     Curl_GetAddrInfoExCancel && Curl_GetAddrInfoExW &&
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_multi_closed`

```
     */
    Curl_multi_closed(data, sock_rd);
    wakeup_close(sock_rd);
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_mutex_acquire`

```

  Curl_mutex_acquire(tsd->mtx);
  if(tsd->done) {
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_mutex_destroy`

```
  if(tsd->mtx) {
    Curl_mutex_destroy(tsd->mtx);
    free(tsd->mtx);
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_mutex_init`

```

  Curl_mutex_init(tsd->mtx);

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_mutex_release`

```
    /* too late, gotta clean up the mess */
    Curl_mutex_release(tsd->mtx);
    destroy_thread_sync_data(tsd);
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_now`

```
    /* should be fine even if this converts to 32-bit */
    timediff_t elapsed = Curl_timediff(Curl_now(),
                                       dat...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_open`

```
 * Curl_resolver_init()
 * Called from curl_easy_init() -> Curl_open() to initialize resolver
 * URL-state specific environment ('resolver' member of ...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_resolver_cancel`

```
 */
void Curl_resolver_cancel(struct Curl_easy *data)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_resolver_cleanup`

```
/*
 * Curl_resolver_cleanup()
 * Called from curl_easy_cleanup() -> Curl_close() to cleanup resolver
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_resolver_duphandle`

```
/*
 * Curl_resolver_duphandle()
 * Called from curl_easy_duphandle() to duplicate resolver URL state-specific
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_resolver_error`

```
    /* a name was not resolved, report error */
    result = Curl_resolver_error(data);

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_resolver_getaddrinfo`

```
 */
struct Curl_addrinfo *Curl_resolver_getaddrinfo(struct Curl_easy *data,
                                                const char *hostname,
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_resolver_getsock`

```

int Curl_resolver_getsock(struct Curl_easy *data, curl_socket_t *socks)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_resolver_global_cleanup`

```
/*
 * Curl_resolver_global_cleanup()
 * Called from curl_global_cleanup() to destroy global resolver environment.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_resolver_global_init`

```
/*
 * Curl_resolver_global_init()
 * Called from curl_global_init() to initialize global resolver environment.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_resolver_init`

```
/*
 * Curl_resolver_init()
 * Called from curl_easy_init() -> Curl_open() to initialize resolver
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_resolver_is_resolved`

```
/*
 * Curl_resolver_is_resolved() is called repeatedly to check if a previous
 * name resolve request has completed. It should also make sure to time-...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_resolver_kill`

```
 */
void Curl_resolver_kill(struct Curl_easy *data)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_resolver_wait_resolv`

```
/*
 * Curl_resolver_wait_resolv()
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_set_dns_interface`

```

CURLcode Curl_set_dns_interface(struct Curl_easy *data,
                                const char *interf)
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_set_dns_local_ip4`

```

CURLcode Curl_set_dns_local_ip4(struct Curl_easy *data,
                                const char *local_ip4)
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_set_dns_local_ip6`

```

CURLcode Curl_set_dns_local_ip6(struct Curl_easy *data,
                                const char *local_ip6)
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_set_dns_servers`

```

CURLcode Curl_set_dns_servers(struct Curl_easy *data,
                              char *servers)
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_thread_create`

```
#ifdef HAVE_GETADDRINFO
  td->thread_hnd = Curl_thread_create(getaddrinfo_thread, &td->tsd);
#else
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_thread_destroy`

```
      if(td->thread_hnd != curl_thread_t_null) {
        Curl_thread_destroy(td->thread_hnd);
        td->thread_hnd = curl_thread_t_null;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_thread_join`

```
      if(td->thread_hnd != curl_thread_t_null)
        Curl_thread_join(&td->thread_hnd);

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_timediff`

```
    /* should be fine even if this converts to 32-bit */
    timediff_t elapsed = Curl_timediff(Curl_now(),
                                       dat...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Curl_win32_impersonating`

```
     Curl_GetAddrInfoExCancel && Curl_GetAddrInfoExW &&
     !Curl_win32_impersonating()) {
#define MAX_NAME_LEN 256 /* max domain name is 253 chars *...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `cache`

```
  /* The tsd->res structure has been copied to async.dns and perhaps the DNS
     cache. Set our copy to NULL so destroy_thread_sync_data does not fre...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `cafirst`

```
  struct Curl_addrinfo *ca;
  struct Curl_addrinfo *cafirst = NULL;
  struct Curl_addrinfo *calast = NULL;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `calast`

```
  struct Curl_addrinfo *cafirst = NULL;
  struct Curl_addrinfo *calast = NULL;
#ifndef CURL_DISABLE_SOCKETPAIR
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `calculate`

```
    WCHAR portbuf[MAX_PORT_LEN];
    /* calculate required length */
    int w_len = MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS, hostname,
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `called`

```
/*
 * Curl_resolver_is_resolved() is called repeatedly to check if a previous
 * name resolve request has completed. It should also make sure to time-...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `caller`

```
    if(td->complete_ev)
      SetEvent(td->complete_ev); /* Notify caller that the query completed */
  }
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `calloc`

```
  (void)easy;
  *resolver = calloc(1, sizeof(struct resdata));
  if(!*resolver)
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `can`

```
 */
void Curl_resolver_cancel(struct Curl_easy *data)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `cancel`

```
 */
void Curl_resolver_cancel(struct Curl_easy *data)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `cancel_ev`

```
  ADDRINFOEXW_ *res;
  HANDLE cancel_ev;
  ADDRINFOEXW_ hints;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `case`

```
 *
 * Returns FALSE in case of failure, otherwise TRUE.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `char`

```
static bool init_resolve_thread(struct Curl_easy *data,
                                const char *hostname, int port,
                              ...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `chars`

```
     !Curl_win32_impersonating()) {
#define MAX_NAME_LEN 256 /* max domain name is 253 chars */
#define MAX_PORT_LEN 8
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `check`

```
/*
 * Curl_resolver_is_resolved() is called repeatedly to check if a previous
 * name resolve request has completed. It should also make sure to time-...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `clang`

```
#endif
#ifdef __clang__
#pragma clang diagnostic push
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `clean`

```
/*
 * Curl_resolver_global_cleanup()
 * Called from curl_global_cleanup() to destroy global resolver environment.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `cleans`

```
/*
 * destroy_async_data() cleans up async resolver data and thread handle.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `cleanup`

```
/*
 * Curl_resolver_global_cleanup()
 * Called from curl_global_cleanup() to destroy global resolver environment.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `client`

```
#endif
      /* DNS has been resolved, signal client task */
      if(wakeup_write(tsd->sock_pair[1], buf, sizeof(buf)) < 0) {
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `close`

```
 * Curl_resolver_cleanup()
 * Called from curl_easy_cleanup() -> Curl_close() to cleanup resolver
 * URL-state specific environment ('resolver' member...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `closed`

```
   * close one end of the socket pair (may be done in resolver thread);
   * the other end (for reading) is always closed in the parent thread.
   */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `complete`

```
#ifdef _WIN32
  HANDLE complete_ev;
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `complete_ev`

```
#ifdef _WIN32
  HANDLE complete_ev;
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `completed`

```
    if(td->complete_ev)
      SetEvent(td->complete_ev); /* Notify caller that the query completed */
  }
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `conformant`

```
#ifdef EAI_NONAME
      /* rfc3493 conformant */
      error = EAI_NONAME;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `conn`

```
#include "curl_threads.h"
#include "connect.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `conn_thread_sync_data`

```

static struct thread_sync_data *conn_thread_sync_data(struct Curl_easy *data)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `connclose`

```
  if(!data->state.async.dns && report)
    connclose(data->conn, "asynch resolve failed");

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `connect`

```
#include "curl_threads.h"
#include "connect.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `connection`

```
/*
 * Cancel all possibly still on-going resolves for this connection.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `const`

```
static bool init_resolve_thread(struct Curl_easy *data,
                                const char *hostname, int port,
                              ...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `continue`

```
      else
        continue;

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `conversion`

```
    if((w_len > 0) && (w_len < MAX_NAME_LEN)) {
      /* do utf8 conversion */
      w_len = MultiByteToWideChar(CP_UTF8, 0, hostname, -1, namebuf, w_...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `convert`

```
        ca->ai_canonname = (void *)((char *)ca->ai_addr + ss_size);
        for(i = 0; i < namelen; ++i) /* convert wide string to ascii */
          ...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `converts`

```
    /* poll for name lookup done with exponential backoff up to 250ms */
    /* should be fine even if this converts to 32-bit */
    timediff_t elaps...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `copied`

```
  result = Curl_addrinfo_callback(data, tsd->sock_error, tsd->res);
  /* The tsd->res structure has been copied to async.dns and perhaps the DNS
     ...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `create`

```
#ifndef CURL_DISABLE_SOCKETPAIR
  /* create socket pair or pipe */
  if(wakeup_create(tsd->sock_pair, FALSE) < 0) {
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `curl_easy_cleanup`

```
 * Curl_resolver_cleanup()
 * Called from curl_easy_cleanup() -> Curl_close() to cleanup resolver
 * URL-state specific environment ('resolver' member...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `curl_easy_duphandle`

```
 * Curl_resolver_duphandle()
 * Called from curl_easy_duphandle() to duplicate resolver URL state-specific
 * environment ('resolver' member of the Ur...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `curl_easy_init`

```
 * Curl_resolver_init()
 * Called from curl_easy_init() -> Curl_open() to initialize resolver
 * URL-state specific environment ('resolver' member of ...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `curl_global_cleanup`

```
 * Curl_resolver_global_cleanup()
 * Called from curl_global_cleanup() to destroy global resolver environment.
 * Does nothing here.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `curl_global_init`

```
 * Curl_resolver_global_init()
 * Called from curl_global_init() to initialize global resolver environment.
 * Does nothing here.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `curl_mutex_t`

```
#endif
  curl_mutex_t *mtx;
  int done;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include "socketpair.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `curl_socket_t`

```
  struct Curl_easy *data;
  curl_socket_t sock_pair[2]; /* eventfd/pipes/socket pair */
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `curl_socklen_t`

```
      ca->ai_protocol  = ai->ai_protocol;
      ca->ai_addrlen   = (curl_socklen_t)ss_size;
      ca->ai_addr      = NULL;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `curl_thread_t`

```
#endif
  curl_thread_t thread_hnd;
  unsigned int poll_interval;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `curl_thread_t_null`

```
#endif
      if(td->thread_hnd != curl_thread_t_null) {
        Curl_thread_destroy(td->thread_hnd);
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `curl_threads`

```
#include "inet_ntop.h"
#include "curl_threads.h"
#include "connect.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `curltime`

```
struct resdata {
  struct curltime start;
};
```

[↑ Back to docs](asyn-thread_c_docs.md)


## D

### `DEBUGASSERT`

```
#ifdef HAVE_GETADDRINFO
  DEBUGASSERT(hints);
  tsd->hints = *hints;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `DNS`

```
  result = Curl_addrinfo_callback(data, tsd->sock_error, tsd->res);
  /* The tsd->res structure has been copied to async.dns and perhaps the DNS
     ...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `DWORD`

```
static VOID WINAPI
query_complete(DWORD err, DWORD bytes, LPWSAOVERLAPPED overlapped)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Data`

```

/* Data for synchronization between resolver thread and its parent */
struct thread_sync_data {
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Destroy`

```

/* Destroy resolver thread synchronization data */
static
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Does`

```
 * Called from curl_global_init() to initialize global resolver environment.
 * Does nothing here.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `data`

```
#include "system_win32.h"
#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `default`

```

  *waitp = 0; /* default to synchronous response */

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `define`

```

#if defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)
#  include <pthread.h>
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `defined`

```

#if defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)
#  include <pthread.h>
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `destroy`

```
 * Curl_resolver_global_cleanup()
 * Called from curl_global_cleanup() to destroy global resolver environment.
 * Does nothing here.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `destroy_async_data`

```

static void destroy_async_data(struct Curl_async *);

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `destroy_thread_sync_data`

```
static
void destroy_thread_sync_data(struct thread_sync_data *tsd)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `destroyed`

```

  /* Copying hostname string because original can be destroyed by parent
   * thread during gethostbyname execution.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `detach`

```
    /*
     * if the thread is still blocking in the resolve syscall, detach it and
     * let the thread do the cleanup...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `diagnostic`

```
#ifdef __clang__
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wcast-align"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `different`

```
      /* copy each structure member individually, member ordering, */
      /* size, or padding might be different for each platform.    */
      ca->...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `dns`

```
  result = Curl_addrinfo_callback(data, tsd->sock_error, tsd->res);
  /* The tsd->res structure has been copied to async.dns and perhaps the DNS
     ...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `does`

```
  /* The tsd->res structure has been copied to async.dns and perhaps the DNS
     cache. Set our copy to NULL so destroy_thread_sync_data does not fre...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `domain`

```
     !Curl_win32_impersonating()) {
#define MAX_NAME_LEN 256 /* max domain name is 253 chars */
#define MAX_PORT_LEN 8
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `done`

```
  curl_mutex_t *mtx;
  int done;
  int port;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `duplicate`

```
 * Curl_resolver_duphandle()
 * Called from curl_easy_duphandle() to duplicate resolver URL state-specific
 * environment ('resolver' member of the Ur...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `during`

```
  /* Copying hostname string because original can be destroyed by parent
   * thread during gethostbyname execution.
   */
```

[↑ Back to docs](asyn-thread_c_docs.md)


## E

### `EAI_MEMORY`

```
#ifdef HAVE_GETADDRINFO
#  define RESOLVER_ENOMEM  EAI_MEMORY
#else
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `EAI_NODATA`

```
      /* rfc3493 obsoleted */
      error = EAI_NODATA;
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `EAI_NONAME`

```
    else if(!cafirst) {
#ifdef EAI_NONAME
      /* rfc3493 conformant */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `EBADF`

```
     * ensure CURLMOPT_SOCKETFUNCTION fires CURL_POLL_REMOVE
     * before the FD is invalidated to avoid EBADF on EPOLL_CTL_DEL
     */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ENOMEM`

```
#ifdef HAVE_GETADDRINFO
#  define RESOLVER_ENOMEM  EAI_MEMORY
#else
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `EPOLL_CTL_DEL`

```
     * ensure CURLMOPT_SOCKETFUNCTION fires CURL_POLL_REMOVE
     * before the FD is invalidated to avoid EBADF on EPOLL_CTL_DEL
     */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ERROR_SUCCESS`

```

  if(error == ERROR_SUCCESS) {
    /* traverse the addrinfo list */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `EXPIRE_ASYNC_NAME`

```
    td->interval_end = elapsed + td->poll_interval;
    Curl_expire(data, td->poll_interval, EXPIRE_ASYNC_NAME);
  }
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `each`

```

      /* copy each structure member individually, member ordering, */
      /* size, or padding might be different for each platform.    */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `early`

```
  tsd->port = port;
  /* Treat the request as done until the thread actually starts so any early
   * cleanup gets done properly.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `easy`

```
 * Curl_resolver_init()
 * Called from curl_easy_init() -> Curl_open() to initialize resolver
 * URL-state specific environment ('resolver' member of ...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `elapsed`

```
    /* should be fine even if this converts to 32-bit */
    timediff_t elapsed = Curl_timediff(Curl_now(),
                                       dat...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `element`

```
      size_t namelen = ai->ai_canonname ? wcslen(ai->ai_canonname) + 1 : 0;
      /* ignore elements with unsupported address family, */
      /* sett...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `elements`

```
      size_t namelen = ai->ai_canonname ? wcslen(ai->ai_canonname) + 1 : 0;
      /* ignore elements with unsupported address family, */
      /* sett...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `else`

```
#  define RESOLVER_ENOMEM  EAI_MEMORY
#else
#  define RESOLVER_ENOMEM  ENOMEM
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `empty`

```

      /* if the return list is empty, this becomes the first element */
      if(!cafirst)
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `enabled`

```
  if((data->conn->ip_version != CURL_IPRESOLVE_V4) && Curl_ipv6works(data)) {
    /* The stack seems to be IPv6-enabled */
    if(data->conn->ip_versi...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `end`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ensure`

```
    /*
     * ensure CURLMOPT_SOCKETFUNCTION fires CURL_POLL_REMOVE
     * before the FD is invalidated to avoid EBADF on EPOLL_CTL_DEL
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `entry`

```
/*
 * 'entry' may be NULL and then no data is returned
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `environment`

```
 * Curl_resolver_global_init()
 * Called from curl_global_init() to initialize global resolver environment.
 * Does nothing here.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `err`

```
#endif
  int sock_error;
  struct Curl_addrinfo *res;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `err_exit`

```
  if(!tsd->mtx)
    goto err_exit;

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `errno`

```
      if(wakeup_write(tsd->sock_pair[1], buf, sizeof(buf)) < 0) {
        /* update sock_erro to errno */
        tsd->sock_error = SOCKERRNO;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `errno_exit`

```
  if(!td)
    goto errno_exit;

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `error`

```
#endif
  int sock_error;
  struct Curl_addrinfo *res;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `errors`

```
 * Returns CURLE_COULDNT_RESOLVE_HOST if the host was not resolved,
 * CURLE_OPERATION_TIMEDOUT if a time-out occurred, or other errors.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `even`

```
  struct Curl_easy *data;
  curl_socket_t sock_pair[2]; /* eventfd/pipes/socket pair */
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `eventfd`

```
  struct Curl_easy *data;
  curl_socket_t sock_pair[2]; /* eventfd/pipes/socket pair */
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `execution`

```
  /* Copying hostname string because original can be destroyed by parent
   * thread during gethostbyname execution.
   */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `exits`

```
/*
 * getaddrinfo_thread() resolves a name and then exits.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `expect`

```
  if(init_resolve_thread(data, hostname, port, NULL)) {
    *waitp = 1; /* expect asynchronous response */
    return NULL;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `expired`

```
    else if(elapsed >= td->interval_end)
      /* Back-off exponentially if last interval expired  */
      td->poll_interval *= 2;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `exponential`

```
  else {
    /* poll for name lookup done with exponential backoff up to 250ms */
    /* should be fine even if this converts to 32-bit */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `exponentially`

```
    else if(elapsed >= td->interval_end)
      /* Back-off exponentially if last interval expired  */
      td->poll_interval *= 2;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)


## F

### `FALSE`

```
  /* create socket pair or pipe */
  if(wakeup_create(tsd->sock_pair, FALSE) < 0) {
    tsd->sock_pair[0] = CURL_SOCKET_BAD;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `For`

```
 *
 * For builds without ARES, but with USE_IPV6, create a resolver thread
 * and wait on it.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `failed`

```

    /* if we failed, also destroy the Curl_addrinfo list */
    if(error) {
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `failf`

```

  failf(data, "getaddrinfo() thread failed");

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `failure`

```
 *
 * Returns FALSE in case of failure, otherwise TRUE.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `family`

```
      size_t namelen = ai->ai_canonname ? wcslen(ai->ai_canonname) + 1 : 0;
      /* ignore elements with unsupported address family, */
      /* sett...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `files`

```
#include "connect.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `fine`

```

#if defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)
#  include <pthread.h>
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `finish`

```
 *
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `fire`

```
    /*
     * ensure CURLMOPT_SOCKETFUNCTION fires CURL_POLL_REMOVE
     * before the FD is invalidated to avoid EBADF on EPOLL_CTL_DEL
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `fires`

```
    /*
     * ensure CURLMOPT_SOCKETFUNCTION fires CURL_POLL_REMOVE
     * before the FD is invalidated to avoid EBADF on EPOLL_CTL_DEL
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `first`

```
  struct Curl_addrinfo *ca;
  struct Curl_addrinfo *cafirst = NULL;
  struct Curl_addrinfo *calast = NULL;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `for`

```
/***********************************************************************
 * Only for threaded name resolves builds
 **********************************...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `free`

```
{
  free(resolver);
}
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `from`

```
 * Curl_resolver_global_init()
 * Called from curl_global_init() to initialize global resolver environment.
 * Does nothing here.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `fully`

```

  /* If we are still resolving, we must wait for the threads to fully clean up,
     unfortunately. Otherwise, we can simply cancel to clean up any r...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `function`

```

/* This function is used to init a threaded resolve */
static bool init_resolve_thread(struct Curl_easy *data,
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)


## G

### `GETSOCK_READSOCK`

```
    td->tsd.data = data;
    ret_val = GETSOCK_READSOCK(0);
  }
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `GetAddrInfoExW`

```
#ifdef _WIN32
/* Thread sync data used by GetAddrInfoExW for win8+ */
struct thread_sync_data_w8
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `gain`

```
/*
 * Until we gain a way to signal the resolver threads to stop early, we must
 * simply wait for them and ignore their results.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `getaddrinfo`

```

static CURLcode getaddrinfo_complete(struct Curl_easy *data)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `getaddrinfo_complete`

```

static CURLcode getaddrinfo_complete(struct Curl_easy *data)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `getaddrinfo_thread`

```
/*
 * getaddrinfo_thread() resolves a name and then exits.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `gethostbyname`

```
  /* Copying hostname string because original can be destroyed by parent
   * thread during gethostbyname execution.
   */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `gethostbyname_thread`

```
/*
 * gethostbyname_thread() resolves a name and then exits.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `gets`

```
  /* Treat the request as done until the thread actually starts so any early
   * cleanup gets done properly.
   */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `getting`

```
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `global`

```
/*
 * Curl_resolver_global_init()
 * Called from curl_global_init() to initialize global resolver environment.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `going`

```
/*
 * Cancel all possibly still on-going resolves for this connection.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `goto`

```
  if(!tsd->mtx)
    goto err_exit;

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `gotta`

```
  if(tsd->done) {
    /* too late, gotta clean up the mess */
    Curl_mutex_release(tsd->mtx);
```

[↑ Back to docs](asyn-thread_c_docs.md)


## H

### `HANDLE`

```
  ADDRINFOEXW_ *res;
  HANDLE cancel_ev;
  ADDRINFOEXW_ hints;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `HAVE_GETADDRINFO`

```

#ifdef HAVE_GETADDRINFO
#  define RESOLVER_ENOMEM  EAI_MEMORY
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `HAVE_PTHREAD_H`

```

#if defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)
#  include <pthread.h>
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `handle`

```
/*
 * Curl_resolver_duphandle()
 * Called from curl_easy_duphandle() to duplicate resolver URL state-specific
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `hang`

```
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `has`

```
#include "hostip.h"
#include "hash.h"
#include "share.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `hash`

```
#include "hostip.h"
#include "hash.h"
#include "share.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `here`

```
 * Called from curl_global_init() to initialize global resolver environment.
 * Does nothing here.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `hints`

```
                                const char *hostname, int port,
                                const struct addrinfo *hints);

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `host`

```
#include "sendf.h"
#include "hostip.h"
#include "hash.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `hostip`

```
#include "sendf.h"
#include "hostip.h"
#include "hash.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `hostname`

```
static bool init_resolve_thread(struct Curl_easy *data,
                                const char *hostname, int port,
                              ...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)


## I

### `INFINITE`

```
        Curl_GetAddrInfoExCancel(&td->tsd.w8.cancel_ev);
        WaitForSingleObject(td->complete_ev, INFINITE);
        CloseHandle(td->complete_ev);
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `IPv6`

```
  if((data->conn->ip_version != CURL_IPRESOLVE_V4) && Curl_ipv6works(data)) {
    /* The stack seems to be IPv6-enabled */
    if(data->conn->ip_versi...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Initialize`

```

/* Initialize resolver thread synchronization data */
static
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ifdef`

```
 **********************************************************************/
#ifdef CURLRES_THREADED

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ifndef`

```
                            duplicate */
#ifndef CURL_DISABLE_SOCKETPAIR
  struct Curl_easy *data;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ignore`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wcast-align"
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ignored`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wcast-align"
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `include`

```

#include "curl_setup.h"
#include "socketpair.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `individually`

```

      /* copy each structure member individually, member ordering, */
      /* size, or padding might be different for each platform.    */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `inet_ntop`

```
#include "multiif.h"
#include "inet_ntop.h"
#include "curl_threads.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `info`

```
                                const char *hostname, int port,
                                const struct addrinfo *hints);

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `init`

```
/*
 * Curl_resolver_global_init()
 * Called from curl_global_init() to initialize global resolver environment.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `init_resolve_thread`

```
/* This function is used to init a threaded resolve */
static bool init_resolve_thread(struct Curl_easy *data,
                                const c...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `init_thread_sync_data`

```
static
int init_thread_sync_data(struct thread_data *td,
                           const char *hostname,
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `initialize`

```
 * Curl_resolver_global_init()
 * Called from curl_global_init() to initialize global resolver environment.
 * Does nothing here.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `interf`

```
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `interface`

```
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `interval`

```
  curl_thread_t thread_hnd;
  unsigned int poll_interval;
  timediff_t interval_end;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `interval_end`

```
  unsigned int poll_interval;
  timediff_t interval_end;
  struct thread_sync_data tsd;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `invalidated`

```
     * ensure CURLMOPT_SOCKETFUNCTION fires CURL_POLL_REMOVE
     * before the FD is invalidated to avoid EBADF on EPOLL_CTL_DEL
     */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ip_version`

```
#ifdef CURLRES_IPV6
  if((data->conn->ip_version != CURL_IPRESOLVE_V4) && Curl_ipv6works(data)) {
    /* The stack seems to be IPv6-enabled */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `its`

```

/* Data for synchronization between resolver thread and its parent */
struct thread_sync_data {
```

[↑ Back to docs](asyn-thread_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)


## L

### `LPWSAOVERLAPPED`

```
static VOID WINAPI
query_complete(DWORD err, DWORD bytes, LPWSAOVERLAPPED overlapped)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `last`

```
#include "connect.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `late`

```
  if(tsd->done) {
    /* too late, gotta clean up the mess */
    Curl_mutex_release(tsd->mtx);
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `length`

```
    WCHAR portbuf[MAX_PORT_LEN];
    /* calculate required length */
    int w_len = MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS, hostname,
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `let`

```
#ifdef _WIN32
  HANDLE complete_ev;
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `list`

```
  if(error == ERROR_SUCCESS) {
    /* traverse the addrinfo list */

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `local_ip4`

```

CURLcode Curl_set_dns_local_ip4(struct Curl_easy *data,
                                const char *local_ip4)
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `local_ip6`

```

CURLcode Curl_set_dns_local_ip6(struct Curl_easy *data,
                                const char *local_ip6)
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `long`

```
 * name resolve request has completed. It should also make sure to time-out if
 * the operation seems to take too long.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `lookup`

```
  else {
    /* poll for name lookup done with exponential backoff up to 250ms */
    /* should be fine even if this converts to 32-bit */
```

[↑ Back to docs](asyn-thread_c_docs.md)


## M

### `MAX_NAME_LEN`

```
     !Curl_win32_impersonating()) {
#define MAX_NAME_LEN 256 /* max domain name is 253 chars */
#define MAX_PORT_LEN 8
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `MAX_PORT_LEN`

```
#define MAX_NAME_LEN 256 /* max domain name is 253 chars */
#define MAX_PORT_LEN 8
    WCHAR namebuf[MAX_NAME_LEN];
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `MB_ERR_INVALID_CHARS`

```
    /* calculate required length */
    int w_len = MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS, hostname,
                                    -...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `MultiByteToWideChar`

```
    /* calculate required length */
    int w_len = MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS, hostname,
                                    -...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `make`

```
 *
 * If 'entry' is non-NULL, make it point to the resolved dns entry
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `malloc`

```

  tsd->mtx = malloc(sizeof(curl_mutex_t));
  if(!tsd->mtx)
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `mark`

```
        if(!td->complete_ev) {
          /* failed to start, mark it as done here for proper cleanup. */
          td->tsd.done = 1;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `max`

```
     !Curl_win32_impersonating()) {
#define MAX_NAME_LEN 256 /* max domain name is 253 chars */
#define MAX_PORT_LEN 8
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `member`

```
 * Called from curl_easy_init() -> Curl_open() to initialize resolver
 * URL-state specific environment ('resolver' member of the UrlState
 * structur...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `memcpy`

```
      ca->ai_addr = (void *)((char *)ca + sizeof(struct Curl_addrinfo));
      memcpy(ca->ai_addr, ai->ai_addr, ss_size);

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `memset`

```
#endif
  memset(tsd, 0, sizeof(*tsd));
}
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `mess`

```
  if(tsd->done) {
    /* too late, gotta clean up the mess */
    Curl_mutex_release(tsd->mtx);
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `might`

```
      /* copy each structure member individually, member ordering, */
      /* size, or padding might be different for each platform.    */
      ca->...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `milli`

```
  int ret_val = 0;
  timediff_t milli;
  timediff_t ms;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `msnprintf`

```

  msnprintf(service, sizeof(service), "%d", tsd->port);

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `mtx`

```
#endif
  curl_mutex_t *mtx;
  int done;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `multi`

```
#include "url.h"
#include "multiif.h"
#include "inet_ntop.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `multiif`

```
#include "url.h"
#include "multiif.h"
#include "inet_ntop.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `must`

```
/*
 * Until we gain a way to signal the resolver threads to stop early, we must
 * simply wait for them and ignore their results.
```

[↑ Back to docs](asyn-thread_c_docs.md)


## N

### `NS_DNS`

```
        }
        err = Curl_GetAddrInfoExW(namebuf, portbuf, NS_DNS,
                                  NULL, &td->tsd.w8.hints, &td->tsd.w8.res,
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `NULL`

```
  /* The tsd->res structure has been copied to async.dns and perhaps the DNS
     cache. Set our copy to NULL so destroy_thread_sync_data does not fre...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Notify`

```
    if(td->complete_ev)
      SetEvent(td->complete_ev); /* Notify caller that the query completed */
  }
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `name`

```
/***********************************************************************
 * Only for threaded name resolves builds
 **********************************...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `namebuf`

```
#define MAX_PORT_LEN 8
    WCHAR namebuf[MAX_NAME_LEN];
    WCHAR portbuf[MAX_PORT_LEN];
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `namelen`

```
    for(ai = res; ai != NULL; ai = ai->ai_next) {
      size_t namelen = ai->ai_canonname ? wcslen(ai->ai_canonname) + 1 : 0;
      /* ignore elements...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `netdb`

```
#ifdef HAVE_NETDB_H
#include <netdb.h>
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `never`

```
  if(td->thread_hnd == curl_thread_t_null) {
    /* The thread never started, so mark it as done here for proper cleanup. */
    td->tsd.done = 1;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `new`

```
/*
 * init_resolve_thread() starts a new thread that performs the actual
 * resolve. This function returns before the resolve is done.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `non`

```
    for(ai = res; ai != NULL; ai = ai->ai_next) {
      size_t namelen = ai->ai_canonname ? wcslen(ai->ai_canonname) + 1 : 0;
      /* ignore elements...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `not`

```
 * Called from curl_global_init() to initialize global resolver environment.
 * Does nothing here.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `nothing`

```
 * Called from curl_global_init() to initialize global resolver environment.
 * Does nothing here.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)


## O

### `OVERLAPPED`

```
{
  OVERLAPPED overlapped;
  ADDRINFOEXW_ *res;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Only`

```
/***********************************************************************
 * Only for threaded name resolves builds
 **********************************...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Otherwise`

```
  /* If we are still resolving, we must wait for the threads to fully clean up,
     unfortunately. Otherwise, we can simply cancel to clean up any re...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `obsoleted`

```
#else
      /* rfc3493 obsoleted */
      error = EAI_NODATA;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `occurred`

```
 * Returns CURLE_COULDNT_RESOLVE_HOST if the host was not resolved,
 * CURLE_OPERATION_TIMEDOUT if a time-out occurred, or other errors.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `off`

```
  else {
    /* poll for name lookup done with exponential backoff up to 250ms */
    /* should be fine even if this converts to 32-bit */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `one`

```
  curl_mutex_t *mtx;
  int done;
  int port;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `operation`

```
 * name resolve request has completed. It should also make sure to time-out if
 * the operation seems to take too long.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `order`

```
#include "connect.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ordering`

```

      /* copy each structure member individually, member ordering, */
      /* size, or padding might be different for each platform.    */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `original`

```

  /* Copying hostname string because original can be destroyed by parent
   * thread during gethostbyname execution.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `other`

```
   * close one end of the socket pair (may be done in resolver thread);
   * the other end (for reading) is always closed in the parent thread.
   */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `otherwise`

```
 *
 * Returns FALSE in case of failure, otherwise TRUE.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `our`

```
  /* The tsd->res structure has been copied to async.dns and perhaps the DNS
     cache. Set our copy to NULL so destroy_thread_sync_data does not fre...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `out`

```

      /* ignore elements without required address info */
      if(!ai->ai_addr || !(ai->ai_addrlen > 0))
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `overlapped`

```
{
  OVERLAPPED overlapped;
  ADDRINFOEXW_ *res;
```

[↑ Back to docs](asyn-thread_c_docs.md)


## P

### `PF_INET`

```
  struct addrinfo hints;
  int pf = PF_INET;
  struct resdata *reslv = (struct resdata *)data->state.async.resolver;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `PF_INET6`

```
    if(data->conn->ip_version == CURL_IPRESOLVE_V6)
      pf = PF_INET6;
    else
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `PF_UNSPEC`

```
    else
      pf = PF_UNSPEC;
  }
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `padding`

```
      /* copy each structure member individually, member ordering, */
      /* size, or padding might be different for each platform.    */
      ca->...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `pair`

```
#include "curl_setup.h"
#include "socketpair.h"

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `parent`

```

/* Data for synchronization between resolver thread and its parent */
struct thread_sync_data {
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `performs`

```
/*
 * init_resolve_thread() starts a new thread that performs the actual
 * resolve. This function returns before the resolve is done.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `perhaps`

```
  result = Curl_addrinfo_callback(data, tsd->sock_error, tsd->res);
  /* The tsd->res structure has been copied to async.dns and perhaps the DNS
     ...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `pipe`

```
  struct Curl_easy *data;
  curl_socket_t sock_pair[2]; /* eventfd/pipes/socket pair */
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `pipes`

```
  struct Curl_easy *data;
  curl_socket_t sock_pair[2]; /* eventfd/pipes/socket pair */
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `platform`

```
      /* copy each structure member individually, member ordering, */
      /* size, or padding might be different for each platform.    */
      ca->...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `platforms`

```
/*
 * Curl_getaddrinfo() - for platforms without getaddrinfo
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `point`

```
 *
 * If 'entry' is non-NULL, make it point to the resolved dns entry
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `poll`

```
  curl_thread_t thread_hnd;
  unsigned int poll_interval;
  timediff_t interval_end;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `poll_interval`

```
  curl_thread_t thread_hnd;
  unsigned int poll_interval;
  timediff_t interval_end;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `polling`

```
  if(td) {
    /* return read fd to client for polling the DNS resolution status */
    socks[0] = td->tsd.sock_pair[0];
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `pop`

```
#ifdef __clang__
#pragma clang diagnostic pop
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `port`

```
static bool init_resolve_thread(struct Curl_easy *data,
                                const char *hostname, int port,
                              ...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `portbuf`

```
    WCHAR namebuf[MAX_NAME_LEN];
    WCHAR portbuf[MAX_PORT_LEN];
    /* calculate required length */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `possibly`

```
/*
 * Cancel all possibly still on-going resolves for this connection.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `pragma`

```
#ifdef __clang__
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wcast-align"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `previous`

```
/*
 * Curl_resolver_is_resolved() is called repeatedly to check if a previous
 * name resolve request has completed. It should also make sure to time-...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `progress`

```
    timediff_t elapsed = Curl_timediff(Curl_now(),
                                       data->progress.t_startsingle);
    if(elapsed < 0)
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `proper`

```
  /* Treat the request as done until the thread actually starts so any early
   * cleanup gets done properly.
   */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `properly`

```
  /* Treat the request as done until the thread actually starts so any early
   * cleanup gets done properly.
   */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `pthread`

```
#if defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)
#  include <pthread.h>
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `push`

```
#ifdef __clang__
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wcast-align"
```

[↑ Back to docs](asyn-thread_c_docs.md)


## Q

### `query`

```
static VOID WINAPI
query_complete(DWORD err, DWORD bytes, LPWSAOVERLAPPED overlapped)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `query_complete`

```
static VOID WINAPI
query_complete(DWORD err, DWORD bytes, LPWSAOVERLAPPED overlapped)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `quick_exit`

```
  if(td && td->thread_hnd != curl_thread_t_null
     && (data->set.quick_exit != 1L))
    (void)thread_wait_resolv(data, NULL, FALSE);
```

[↑ Back to docs](asyn-thread_c_docs.md)


## R

### `RESOLVER_ENOMEM`

```
#ifdef HAVE_GETADDRINFO
#  define RESOLVER_ENOMEM  EAI_MEMORY
#else
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Returns`

```
 *
 * Returns FALSE in case of failure, otherwise TRUE.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `read`

```
/***********************************************************************
 * Only for threaded name resolves builds
 **********************************...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `reading`

```
   * close one end of the socket pair (may be done in resolver thread);
   * the other end (for reading) is always closed in the parent thread.
   */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `repeatedly`

```
/*
 * Curl_resolver_is_resolved() is called repeatedly to check if a previous
 * name resolve request has completed. It should also make sure to time-...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `report`

```
                                   struct Curl_dns_entry **entry,
                                   bool report)
{
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `request`

```
  tsd->port = port;
  /* Treat the request as done until the thread actually starts so any early
   * cleanup gets done properly.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `required`

```

      /* ignore elements without required address info */
      if(!ai->ai_addr || !(ai->ai_addrlen > 0))
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `resdata`

```

struct resdata {
  struct curltime start;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `reslv`

```
  timediff_t ms;
  struct resdata *reslv = (struct resdata *)data->state.async.resolver;
#ifndef CURL_DISABLE_SOCKETPAIR
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `resolution`

```
  if(td) {
    /* return read fd to client for polling the DNS resolution status */
    socks[0] = td->tsd.sock_pair[0];
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `resolve`

```
/***********************************************************************
 * Only for threaded name resolves builds
 **********************************...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `resolved`

```
#endif
      /* DNS has been resolved, signal client task */
      if(wakeup_write(tsd->sock_pair[1], buf, sizeof(buf)) < 0) {
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `resolver`

```
/*
 * Curl_resolver_global_init()
 * Called from curl_global_init() to initialize global resolver environment.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `resolves`

```
/***********************************************************************
 * Only for threaded name resolves builds
 **********************************...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `resolving`

```

  /* If we are still resolving, we must wait for the threads to fully clean up,
     unfortunately. Otherwise, we can simply cancel to clean up any r...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `response`

```

  *waitp = 0; /* default to synchronous response */

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `result`

```
  struct thread_sync_data *tsd = conn_thread_sync_data(data);
  CURLcode result;

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `results`

```
 * Until we gain a way to signal the resolver threads to stop early, we must
 * simply wait for them and ignore their results.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `ret_val`

```
{
  int ret_val = 0;
  timediff_t milli;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `return`

```
{
  return CURLE_OK;
}
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `returned`

```
/*
 * 'entry' may be NULL and then no data is returned
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `returns`

```
 * init_resolve_thread() starts a new thread that performs the actual
 * resolve. This function returns before the resolve is done.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `rfc3493`

```
#ifdef EAI_NONAME
      /* rfc3493 conformant */
      error = EAI_NONAME;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `risk`

```
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)


## S

### `SET_SOCKERRNO`

```
#ifdef USE_WINSOCK
      SET_SOCKERRNO(error);
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `SOCKERRNO`

```
#ifdef USE_WINSOCK
      SET_SOCKERRNO(error);
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `SOCK_DGRAM`

```
  hints.ai_socktype = (data->conn->transport == TRNSPRT_TCP)?
    SOCK_STREAM : SOCK_DGRAM;

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `SOCK_STREAM`

```
  hints.ai_socktype = (data->conn->transport == TRNSPRT_TCP)?
    SOCK_STREAM : SOCK_DGRAM;

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Set`

```
  /* The tsd->res structure has been copied to async.dns and perhaps the DNS
     cache. Set our copy to NULL so destroy_thread_sync_data does not fre...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `SetEvent`

```
    if(td->complete_ev)
      SetEvent(td->complete_ev); /* Notify caller that the query completed */
  }
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Start`

```
    if(td->poll_interval == 0)
      /* Start at 1ms poll interval */
      td->poll_interval = 1;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `seems`

```
 * name resolve request has completed. It should also make sure to time-out if
 * the operation seems to take too long.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `self`

```
#endif
  struct thread_data *td; /* for thread-self cleanup */
};
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `sendf`

```
#include "urldata.h"
#include "sendf.h"
#include "hostip.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `servers`

```

CURLcode Curl_set_dns_servers(struct Curl_easy *data,
                              char *servers)
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `service`

```
  struct thread_data *td = tsd->td;
  char service[12];
  int rc;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `set`

```

#include "curl_setup.h"
#include "socketpair.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `settle`

```
      /* ignore elements with unsupported address family, */
      /* settle family-specific sockaddr structure size.  */
      if(ai->ai_family == AF...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `share`

```
#include "hash.h"
#include "share.h"
#include "url.h"
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `signal`

```
#endif
      /* DNS has been resolved, signal client task */
      if(wakeup_write(tsd->sock_pair[1], buf, sizeof(buf)) < 0) {
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `simply`

```
 * Until we gain a way to signal the resolver threads to stop early, we must
 * simply wait for them and ignore their results.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `since`

```
 *
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
```

[↑ Back to docs](asyn-thread_c_docs.md)


## T

### `TRNSPRT_TCP`

```
  hints.ai_family = pf;
  hints.ai_socktype = (data->conn->transport == TRNSPRT_TCP)?
    SOCK_STREAM : SOCK_DGRAM;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `TRUE`

```
 *
 * Returns FALSE in case of failure, otherwise TRUE.
 */
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Thread`

```
#ifdef _WIN32
/* Thread sync data used by GetAddrInfoExW for win8+ */
struct thread_sync_data_w8
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Treat`

```
  tsd->port = port;
  /* Treat the request as done until the thread actually starts so any early
   * cleanup gets done properly.
```

[↑ Back to docs](asyn-thread_c_docs.md)


## U

### `URL`

```
 **********************************************************************/
#ifdef CURLRES_THREADED

```

[↑ Back to docs](asyn-thread_c_docs.md)

### `USE_EVENTFD`

```
#ifndef CURL_DISABLE_SOCKETPAIR
#ifdef USE_EVENTFD
  const void *buf;
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `USE_IPV6`

```
        ss_size = sizeof(struct sockaddr_in);
#ifdef USE_IPV6
      else if(ai->ai_family == AF_INET6)
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `USE_THREADS_POSIX`

```

#if defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)
#  include <pthread.h>
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `USE_WINSOCK`

```
#endif
#ifdef USE_WINSOCK
      SET_SOCKERRNO(error);
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Until`

```
/*
 * Until we gain a way to signal the resolver threads to stop early, we must
 * simply wait for them and ignore their results.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `UrlState`

```
 * Called from curl_easy_init() -> Curl_open() to initialize resolver
 * URL-state specific environment ('resolver' member of the UrlState
 * structur...
```

[↑ Back to docs](asyn-thread_c_docs.md)


## V

### `VOID`

```
#ifdef _WIN32
static VOID WINAPI
query_complete(DWORD err, DWORD bytes, LPWSAOVERLAPPED overlapped)
```

[↑ Back to docs](asyn-thread_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `WCHAR`

```
#define MAX_PORT_LEN 8
    WCHAR namebuf[MAX_NAME_LEN];
    WCHAR portbuf[MAX_PORT_LEN];
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `WINAPI`

```
#ifdef _WIN32
static VOID WINAPI
query_complete(DWORD err, DWORD bytes, LPWSAOVERLAPPED overlapped)
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `WSA_IO_PENDING`

```
                                  &query_complete, &td->tsd.w8.cancel_ev);
        if(err != WSA_IO_PENDING)
          query_complete((DWORD)err, 0, &...
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `WaitForSingleObject`

```
        Curl_GetAddrInfoExCancel(&td->tsd.w8.cancel_ev);
        WaitForSingleObject(td->complete_ev, INFINITE);
        CloseHandle(td->complete_ev);
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Waits`

```
 *
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
```

[↑ Back to docs](asyn-thread_c_docs.md)

### `Wcast`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wcast-align"
#endif
```

[↑ Back to docs](asyn-thread_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn-thread_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
