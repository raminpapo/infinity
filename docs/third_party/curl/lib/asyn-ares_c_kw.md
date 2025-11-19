# Keywords Index: asyn-ares.c

**Source:** `third_party/curl/lib/asyn-ares.c`
**Total Keywords:** 500

---


## A

### `AF_INET`

```
    /* settle family-specific sockaddr structure size.  */
    if(ai->ai_family == AF_INET)
      ss_size = sizeof(struct sockaddr_in);
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `AF_INET6`

```
#ifdef USE_IPV6
    else if(ai->ai_family == AF_INET6)
      ss_size = sizeof(struct sockaddr_in6);
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `API`

```
 * Only for ares-enabled builds
 * And only for functions that fulfill the asynch resolver backend API
 * as defined in asyn.h, nothing else belongs i...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_AI_NUMERICSERV`

```
       */
      hints.ai_flags = ARES_AI_NUMERICSERV;
      msnprintf(service, sizeof(service), "%d", port);
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_EBADSTR`

```
  case ARES_ENODATA:
  case ARES_EBADSTR:
  default:
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_ECANCELLED`

```
    /* Cancel the raw c-ares request, which will fire query_completed_cb() with
       ARES_ECANCELLED synchronously for all pending responses. This w...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_EDESTRUCTION`

```

  if(ARES_EDESTRUCTION == status)
    /* when this ares handle is getting destroyed, the 'arg' pointer may not
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_ENODATA`

```
       /* Only these c-ares status values count as "definitive" for these
          purposes. For example, ARES_ENODATA is what we expect when there i...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_ENOMEM`

```
  if(status != ARES_SUCCESS) {
    if(status == ARES_ENOMEM)
      return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_ENOTFOUND`

```
          responses, or us cancelling the request. */
       && (status == ARES_SUCCESS || status == ARES_ENOTFOUND)) {
      /* Right now, there can ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_ENOTINITIALIZED`

```
    break;
  case ARES_ENOTINITIALIZED:
  case ARES_ENODATA:
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_GETSOCK_MAXNUM`

```
  int bitmask;
  ares_socket_t socks[ARES_GETSOCK_MAXNUM];
  struct pollfd pfd[ARES_GETSOCK_MAXNUM];
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_GETSOCK_READABLE`

```
    pfd[i].revents = 0;
    if(ARES_GETSOCK_READABLE(bitmask, i)) {
      pfd[i].fd = socks[i];
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_GETSOCK_WRITABLE`

```
    }
    if(ARES_GETSOCK_WRITABLE(bitmask, i)) {
      pfd[i].fd = socks[i];
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_LIB_INIT_ALL`

```
#ifdef CARES_HAVE_ARES_LIBRARY_INIT
  if(ares_library_init(ARES_LIB_INIT_ALL)) {
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_OPT_SOCK_STATE_CB`

```
  struct ares_options options;
  int optmask = ARES_OPT_SOCK_STATE_CB;
  options.sock_state_cb = sock_state_cb;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_OPT_TIMEOUTMS`

```
    options.timeout = CARES_TIMEOUT_PER_ATTEMPT;
    optmask |= ARES_OPT_TIMEOUTMS;
  }
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_SOCKET_BAD`

```
       above, as otherwise the ares name resolve will not timeout! */
    ares_process_fd((ares_channel)data->state.async.resolver, ARES_SOCKET_BAD,
 ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_SUCCESS`

```
  status = ares_init_options((ares_channel*)resolver, &options, optmask);
  if(status != ARES_SUCCESS) {
    if(status == ARES_ENOMEM)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ARES_VERSION`

```

#if ARES_VERSION >= 0x010500
/* c-ares 1.5.0 or later, the callback proto is modified */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Add`

```
  {
    /* Add the new results to the list of old results. */
    struct Curl_addrinfo *ai_tail = ai;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `After`

```
         better to "waste" that request instead of trying to guess the perfect
         timeout to prevent it. After all, we do not even know where in...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `And`

```
 * Only for ares-enabled builds
 * And only for functions that fulfill the asynch resolver backend API
 * as defined in asyn.h, nothing else belongs i...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Ares`

```
      /* Since the service is a numerical one, set the hint flags
       * accordingly to save a call to getservbyname in inside C-Ares
       */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Ask`

```
 *
 * 1) Ask ares what sockets it currently plays with, then
 * 2) wait for the timeout period to check for action on ares' sockets.
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `about`

```
       "definitive" response from one of a set of parallel queries, we need to
       think about how long we are willing to wait for more responses. ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `above`

```
    /* Call ares_process() unconditionally here, even if we simply timed out
       above, as otherwise the ares name resolve will not timeout! */
   ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `accordingly`

```
      /* Since the service is a numerical one, set the hint flags
       * accordingly to save a call to getservbyname in inside C-Ares
       */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `act`

```
 * 1) Ask ares what sockets it currently plays with, then
 * 2) wait for the timeout period to check for action on ares' sockets.
 * 3) tell ares to a...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `action`

```
 * 1) Ask ares what sockets it currently plays with, then
 * 2) wait for the timeout period to check for action on ares' sockets.
 * 3) tell ares to a...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `actually`

```
         Eyeballs, we do not want to wait _too_ long or users will think
         requests are slow when IPv6 lookups do not actually work (but IPv4
 ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `add`

```
#if ARES_VERSION >= 0x011000
/* 1.16.0 or later has ares_getaddrinfo */
#define HAVE_CARES_GETADDRINFO 1
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `additional`

```

/* How long we are willing to wait for additional parallel responses after
   obtaining a "definitive" one. For old c-ares without getaddrinfo.
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `address`

```
         talking to a pool of DNS servers that can only successfully resolve
         IPv4 address, for example).

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `addresses`

```

         So, now that we have a usable answer (some IPv4 addresses, some IPv6
         addresses, or "no such domain"), we start a timeout for the re...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `addrinfo_cb`

```

static void addrinfo_cb(void *arg, int status, int timeouts,
                        struct ares_addrinfo *result)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `affect`

```
          aggressive in our timeouts for the other response. Other errors are
          either a result of bad input (which should affect all parallel...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `after`

```

/* How long we are willing to wait for additional parallel responses after
   obtaining a "definitive" one. For old c-ares without getaddrinfo.
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `aggressive`

```
          no IPv6 entry for a domain name, and that is not a reason to get more
          aggressive in our timeouts for the other response. Other err...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ai_addr`

```
    /* ignore elements without required address info */
    if(!ai->ai_addr || !(ai->ai_addrlen > 0))
      continue;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ai_addrlen`

```
    /* ignore elements without required address info */
    if(!ai->ai_addr || !(ai->ai_addrlen > 0))
      continue;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ai_canonname`

```
    ca->ai_addr      = NULL;
    ca->ai_canonname = NULL;
    ca->ai_next      = NULL;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ai_family`

```
#ifdef USE_IPV6 /* CURLRES_IPV6 */
  if(res->temp_ai && res->temp_ai->ai_family == PF_INET6) {
    /* We have results already, put the new IPv6 entrie...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ai_flags`

```

    ca->ai_flags     = ai->ai_flags;
    ca->ai_family    = ai->ai_family;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ai_next`

```

    while(temp_ai_tail->ai_next)
      temp_ai_tail = temp_ai_tail->ai_next;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ai_protocol`

```
    ca->ai_socktype  = ai->ai_socktype;
    ca->ai_protocol  = ai->ai_protocol;
    ca->ai_addrlen   = (curl_socklen_t)ss_size;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ai_socktype`

```
    ca->ai_family    = ai->ai_family;
    ca->ai_socktype  = ai->ai_socktype;
    ca->ai_protocol  = ai->ai_protocol;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ai_tail`

```
       list. */
    struct Curl_addrinfo *temp_ai_tail = res->temp_ai;

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `align`

```
         longer because it needs more time or only the second DNS server can
         fulfill it successfully. But, to align with the philosophy of Ha...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `all`

```
#include <ares.h>
#include <ares_version.h> /* really old c-ares did not include this by
                             itself */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `already`

```

     if c-ares >= 1.20.0 it already has the timeout to 2s, curl does not need
     to set the timeout value;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `always`

```

   This is intended to equal the c-ares default timeout. cURL always uses that
   default value. Unfortunately, c-ares does not expose its default ti...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `amount`

```

         We simply wait an additional amount of time equal to the default
         c-ares query timeout. That is enough time for a typical parallel
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `answer`

```

         So, now that we have a usable answer (some IPv4 addresses, some IPv6
         addresses, or "no such domain"), we start a timeout for the re...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `any`

```
  /* We do not need to check the resolver state because we can be called safely
     at any time and we always do the same thing. */
  Curl_resolver_c...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares`

```
/***********************************************************************
 * Only for ares-enabled builds
 * And only for functions that fulfill the as...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares2addr`

```
/*
 * ares2addr() converts an address list provided by c-ares to an internal
 * libcurl compatible list
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_addrinfo`

```
 */
static struct Curl_addrinfo *ares2addr(struct ares_addrinfo_node *node)
{
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_addrinfo_hints`

```
    {
      struct ares_addrinfo_hints hints;
      char service[12];
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_addrinfo_node`

```
 */
static struct Curl_addrinfo *ares2addr(struct ares_addrinfo_node *node)
{
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_cancel`

```
  if(data->state.async.resolver)
    ares_cancel((ares_channel)data->state.async.resolver);
  destroy_async_data(&data->state.async);
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_channel`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Fills the passed pointer by the initialized ares_channel.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_destroy`

```
{
  ares_destroy((ares_channel)resolver);
}
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_dup`

```
  /*
   * it would be better to call ares_dup instead, but right now
   * it is not possible to set 'sock_state_cb_data' outside of
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_freeaddrinfo`

```
    res->last_status = CURL_ASYNC_SUCCESS;
    ares_freeaddrinfo(result);
  }
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_getaddrinfo`

```
#if ARES_VERSION >= 0x011000
/* 1.16.0 or later has ares_getaddrinfo */
#define HAVE_CARES_GETADDRINFO 1
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_gethostbyname`

```
 * ares_query_completed_cb() is the callback that ares will call when
 * the host query initiated by ares_gethostbyname() from Curl_getaddrinfo(),
 * ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_getsock`

```
  long milli;
  int max = ares_getsock((ares_channel)data->state.async.resolver,
                         (ares_socket_t *)socks, MAX_SOCKSPEREASYHAND...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_init_options`

```

  status = ares_init_options((ares_channel*)resolver, &options, optmask);
  if(status != ARES_SUCCESS) {
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_library_cleanup`

```
#ifdef CARES_HAVE_ARES_LIBRARY_CLEANUP
  ares_library_cleanup();
#endif
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_library_init`

```
#ifdef CARES_HAVE_ARES_LIBRARY_INIT
  if(ares_library_init(ARES_LIB_INIT_ALL)) {
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_options`

```
  int status;
  struct ares_options options;
  int optmask = ARES_OPT_SOCK_STATE_CB;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_process`

```
  if(!nfds)
    /* Call ares_process() unconditionally here, even if we simply timed out
       above, as otherwise the ares name resolve will not tim...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_process_fd`

```
       above, as otherwise the ares name resolve will not timeout! */
    ares_process_fd((ares_channel)data->state.async.resolver, ARES_SOCKET_BAD,
 ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_query_completed_cb`

```
/*
 * ares_query_completed_cb() is the callback that ares will call when
 * the host query initiated by ares_gethostbyname() from Curl_getaddrinfo(),
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_result`

```
  CURLcode result = CURLE_NOT_BUILT_IN;
  int ares_result;

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_set_local_dev`

```

  ares_set_local_dev((ares_channel)data->state.async.resolver, interf);

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_set_local_ip4`

```

  ares_set_local_ip4((ares_channel)data->state.async.resolver,
                     ntohl(a4.s_addr));
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_set_local_ip6`

```

  ares_set_local_ip6((ares_channel)data->state.async.resolver, a6);

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_set_servers_csv`

```
#else
  ares_result = ares_set_servers_csv(data->state.async.resolver, servers);
#endif
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_set_servers_ports_csv`

```
#ifdef HAVE_CARES_PORTS_CSV
  ares_result = ares_set_servers_ports_csv(data->state.async.resolver,
                                           servers)...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_socket_t`

```

static void sock_state_cb(void *data, ares_socket_t socket_fd,
                          int readable, int writable)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_timeout`

```

  timeout = ares_timeout((ares_channel)data->state.async.resolver, &maxtime,
                         &timebuf);
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_ver`

```
#include <ares.h>
#include <ares_version.h> /* really old c-ares did not include this by
                             itself */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ares_version`

```
#include <ares.h>
#include <ares_version.h> /* really old c-ares did not include this by
                             itself */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `areschannel`

```

      /* areschannel is already setup in the Curl_open() function */
      ares_gethostbyname((ares_channel)data->state.async.resolver, hostname,
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `arg`

```
 */
static void query_completed_cb(void *arg,  /* (struct connectdata *) */
                               int status,
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `argument`

```
 * Returns name information about the given hostname and port number. If
 * successful, the 'hostent' is returned and the fourth argument will point t...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `arrive`

```
         c-ares query timeout. That is enough time for a typical parallel
         response to arrive without being "too long". Even on a network
    ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ask`

```
  struct ares_options options;
  int optmask = ARES_OPT_SOCK_STATE_CB;
  options.sock_state_cb = sock_state_cb;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `asyn`

```
 * Only for ares-enabled builds
 * And only for functions that fulfill the asynch resolver backend API
 * as defined in asyn.h, nothing else belongs i...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `async`

```
 * Only for ares-enabled builds
 * And only for functions that fulfill the asynch resolver backend API
 * as defined in asyn.h, nothing else belongs i...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `asynch`

```
 * Only for ares-enabled builds
 * And only for functions that fulfill the asynch resolver backend API
 * as defined in asyn.h, nothing else belongs i...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `asynchronous`

```
/*
 * Curl_resolver_global_init() - the generic low-level asynchronous name
 * resolve API. Called from curl_global_init() to initialize global resolv...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `avoided`

```
 *
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
```

[↑ Back to docs](asyn-ares_c_docs.md)


## B

### `But`

```
         longer because it needs more time or only the second DNS server can
         fulfill it successfully. But, to align with the philosophy of Ha...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `back`

```
 * Only for ares-enabled builds
 * And only for functions that fulfill the asynch resolver backend API
 * as defined in asyn.h, nothing else belongs i...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `backend`

```
 * Only for ares-enabled builds
 * And only for functions that fulfill the asynch resolver backend API
 * as defined in asyn.h, nothing else belongs i...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `bad`

```
          aggressive in our timeouts for the other response. Other errors are
          either a result of bad input (which should affect all parallel...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `based`

```
         the first place. Without modifying c-ares, we cannot know exactly
         where in its retry cycle we are. We could guess based on how much
...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `bearable`

```
         c-ares timeout (5 seconds) plus the round trip time for the successful
         request, which seems bearable. The downside is that c-ares mi...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `because`

```
{
  /* We do not need to check the resolver state because we can be called safely
     at any time and we always do the same thing. */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `becomes`

```

    /* if the return list is empty, this becomes the first element */
    if(!cafirst)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `before`

```
  /* make sure that all other returns from this function should destroy the
     ares channel before returning error! */
}
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `being`

```
         c-ares query timeout. That is enough time for a typical parallel
         response to arrive without being "too long". Even on a network
    ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `belongs`

```
 * And only for functions that fulfill the asynch resolver backend API
 * as defined in asyn.h, nothing else belongs in this file!
 ******************...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `better`

```
  /*
   * it would be better to call ares_dup instead, but right now
   * it is not possible to set 'sock_state_cb_data' outside of
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `bind`

```
  if((!local_ip4) || (local_ip4[0] == 0)) {
    a4.s_addr = 0; /* disabled: do not bind to a specific address */
  }
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `bitmap`

```
 *
 * Returns: sockets-in-use-bitmap
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `bitmask`

```
  int nfds;
  int bitmask;
  ares_socket_t socks[ARES_GETSOCK_MAXNUM];
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `block`

```
 * We are equivalent to Curl_resolver_cancel() for the c-ares resolver. We
 * never block.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `bogus`

```

    /* ignore elements with bogus address size */
    if((size_t)ai->ai_addrlen < ss_size)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `bother`

```
      /* Right now, there can only be up to two parallel queries, so do not
         bother handling any other cases. */
      DEBUGASSERT(res->num_pe...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `break`

```
    else
      break;
  }
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `builds`

```
/***********************************************************************
 * Only for ares-enabled builds
 * And only for functions that fulfill the as...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn-ares_c_docs.md)


## C

### `CARES_HAVE_ARES_LIBRARY_CLEANUP`

```
{
#ifdef CARES_HAVE_ARES_LIBRARY_CLEANUP
  ares_library_cleanup();
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CARES_HAVE_ARES_LIBRARY_INIT`

```
{
#ifdef CARES_HAVE_ARES_LIBRARY_INIT
  if(ares_library_init(ARES_LIB_INIT_ALL)) {
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CARES_STATICLIB`

```

#if defined(CURL_STATICLIB) && !defined(CARES_STATICLIB) &&   \
  defined(_WIN32)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CARES_TIMEOUT_PER_ATTEMPT`

```

#define CARES_TIMEOUT_PER_ATTEMPT 2000

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
    if(Curl_pgrsUpdate(data))
      result = CURLE_ABORTED_BY_CALLBACK;
    else {
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
    DEBUGF(infof(data, "bad servers set"));
    result = CURLE_BAD_FUNCTION_ARGUMENT;
    break;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURLE_COULDNT_RESOLVE_HOST`

```
 *
 * Returns CURLE_COULDNT_RESOLVE_HOST if the host was not resolved,
 * CURLE_OPERATION_TIMEDOUT if a time-out occurred, or other errors.
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURLE_FAILED_INIT`

```
  if(ares_library_init(ARES_LIB_INIT_ALL)) {
    return CURLE_FAILED_INIT;
  }
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
{
  CURLcode result = CURLE_NOT_BUILT_IN;
  int ares_result;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURLE_OK`

```
  ares_version(&ares_ver);
  return CURLE_OK;
}
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
 * Returns CURLE_COULDNT_RESOLVE_HOST if the host was not resolved,
 * CURLE_OPERATION_TIMEDOUT if a time-out occurred, or other errors.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(status == ARES_ENOMEM)
      return CURLE_OUT_OF_MEMORY;
    else
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURLE_UNRECOVERABLE_POLL`

```
  if(waitperform(data, 0) < 0)
    return CURLE_UNRECOVERABLE_POLL;

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURLRES_ARES`

```

#ifdef CURLRES_ARES

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURLRES_IPV6`

```

#ifdef USE_IPV6 /* CURLRES_IPV6 */
  if(res->temp_ai && res->temp_ai->ai_family == PF_INET6) {
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURL_ASYNC_SUCCESS`

```

    if(CURL_ASYNC_SUCCESS == status) {
      struct Curl_addrinfo *ai = Curl_he2ai(hostent, data->state.async.port);
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURL_IPRESOLVE_V4`

```
#ifdef CURLRES_IPV6
      if((data->conn->ip_version != CURL_IPRESOLVE_V4) &&
         Curl_ipv6works(data)) {
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURL_IPRESOLVE_V6`

```
        /* The stack seems to be IPv6-enabled */
        if(data->conn->ip_version == CURL_IPRESOLVE_V6)
          pf = PF_INET6;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURL_STATICLIB`

```

#if defined(CURL_STATICLIB) && !defined(CARES_STATICLIB) &&   \
  defined(_WIN32)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURL_TIMEOUT_RESOLVE`

```

  maxtime.tv_sec = CURL_TIMEOUT_RESOLVE;
  maxtime.tv_usec = 0;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_resolver_init(struct Curl_easy *easy, void **resolver)
{
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Call`

```
 * Curl_resolver_global_init() - the generic low-level asynchronous name
 * resolve API. Called from curl_global_init() to initialize global resolver
...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Called`

```
 * Curl_resolver_global_init() - the generic low-level asynchronous name
 * resolve API. Called from curl_global_init() to initialize global resolver
...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Cancel`

```
/*
 * Cancel all possibly still on-going resolves for this connection.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Connects`

```

/* Connects results to the list */
static void compound_results(struct thread_data *res,
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_addrinfo`

```
  int num_pending; /* number of outstanding c-ares requests */
  struct Curl_addrinfo *temp_ai; /* intermediary result while fetching c-ares
         ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_addrinfo_callback`

```
  if(res && !res->num_pending) {
    (void)Curl_addrinfo_callback(data, res->last_status, res->temp_ai);
    /* temp_ai ownership is moved to the conn...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_async`

```

static void destroy_async_data(struct Curl_async *async);

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_close`

```
 *
 * Called from curl_easy_cleanup() -> Curl_close() to cleanup resolver
 * URL-state specific environment ('resolver' member of the UrlState
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_dns_entry`

```
CURLcode Curl_resolver_is_resolved(struct Curl_easy *data,
                                   struct Curl_dns_entry **dns)
{
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_easy`

```
{
  struct Curl_easy *easy = data;
  if(!readable && !writable) {
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_expire`

```
    milli += 10;
  Curl_expire(data, milli, EXPIRE_ASYNC_NAME);

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_freeaddrinfo`

```
      if(res->temp_ai) {
        Curl_freeaddrinfo(res->temp_ai);
        res->temp_ai = NULL;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_getaddrinfo`

```
 * ares_query_completed_cb() is the callback that ares will call when
 * the host query initiated by ares_gethostbyname() from Curl_getaddrinfo(),
 * ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_he2ai`

```
    if(CURL_ASYNC_SUCCESS == status) {
      struct Curl_addrinfo *ai = Curl_he2ai(hostent, data->state.async.port);
      if(ai) {
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_inet_pton`

```
  else {
    if(Curl_inet_pton(AF_INET, local_ip4, &a4) != 1) {
      DEBUGF(infof(data, "bad DNS IPv4 address"));
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_ipv6works`

```
      if((data->conn->ip_version != CURL_IPRESOLVE_V4) &&
         Curl_ipv6works(data)) {
        /* The stack seems to be IPv6-enabled */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_multi_closed`

```
    DEBUGASSERT(easy);
    Curl_multi_closed(easy, socket_fd);
  }
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_now`

```
         || res->happy_eyeballs_dns_time.tv_usec)
     && (Curl_timediff(Curl_now(), res->happy_eyeballs_dns_time)
         >= HAPPY_EYEBALLS_DNS_TIME...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_open`

```
 *
 * Called from curl_easy_init() -> Curl_open() to initialize resolver
 * URL-state specific environment ('resolver' member of the UrlState
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_pgrsUpdate`

```

    if(Curl_pgrsUpdate(data))
      result = CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_poll`

```
  if(num) {
    nfds = Curl_poll(pfd, (unsigned int)num, timeout_ms);
    if(nfds < 0)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_resolver_cancel`

```
 */
void Curl_resolver_cancel(struct Curl_easy *data)
{
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_resolver_cleanup`

```
/*
 * Curl_resolver_cleanup()
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_resolver_duphandle`

```
/*
 * Curl_resolver_duphandle()
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_resolver_error`

```
    if(!data->state.async.dns)
      result = Curl_resolver_error(data);
    else
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_resolver_getaddrinfo`

```
       complementary IPv4 or IPv6 lookups that we started in parallel in
       Curl_resolver_getaddrinfo() (for Happy Eyeballs). If we have got a
   ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_resolver_getsock`

```
/*
 * Curl_resolver_getsock() is called when someone from the outside world
 * (using curl_multi_fdset()) wants to get our fd_set setup and we are tal...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_resolver_global_cleanup`

```
/*
 * Curl_resolver_global_cleanup()
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_resolver_global_init`

```
/*
 * Curl_resolver_global_init() - the generic low-level asynchronous name
 * resolve API. Called from curl_global_init() to initialize global resolv...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_resolver_init`

```
/*
 * Curl_resolver_init()
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_resolver_is_resolved`

```
/*
 * Curl_resolver_is_resolved() is called repeatedly to check if a previous
 * name resolve request has completed. It should also make sure to time-...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_resolver_kill`

```
 */
void Curl_resolver_kill(struct Curl_easy *data)
{
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_resolver_wait_resolv`

```
/*
 * Curl_resolver_wait_resolv()
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_set_dns_interface`

```

CURLcode Curl_set_dns_interface(struct Curl_easy *data,
                                const char *interf)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_set_dns_local_ip4`

```

CURLcode Curl_set_dns_local_ip4(struct Curl_easy *data,
                                const char *local_ip4)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_set_dns_local_ip6`

```

CURLcode Curl_set_dns_local_ip6(struct Curl_easy *data,
                                const char *local_ip6)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_set_dns_servers`

```

CURLcode Curl_set_dns_servers(struct Curl_easy *data,
                              char *servers)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_timediff`

```
         || res->happy_eyeballs_dns_time.tv_usec)
     && (Curl_timediff(Curl_now(), res->happy_eyeballs_dns_time)
         >= HAPPY_EYEBALLS_DNS_TIME...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Curl_timeleft`

```

  timeout = Curl_timeleft(data, &now, TRUE);
  if(timeout < 0) {
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `cache`

```
  /* Operation complete, if the lookup was successful we now have the entry
     in the cache. */
  if(entry)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `cafirst`

```
  struct ares_addrinfo_node *ai;
  struct Curl_addrinfo *cafirst = NULL;
  struct Curl_addrinfo *calast = NULL;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `calast`

```
  struct Curl_addrinfo *cafirst = NULL;
  struct Curl_addrinfo *calast = NULL;
  int error = 0;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `call`

```
#if ARES_VERSION >= 0x010500
/* c-ares 1.5.0 or later, the callback proto is modified */
#define HAVE_CARES_CALLBACK_TIMEOUTS 1
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `callback`

```
#if ARES_VERSION >= 0x010500
/* c-ares 1.5.0 or later, the callback proto is modified */
#define HAVE_CARES_CALLBACK_TIMEOUTS 1
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `called`

```
{
  /* We do not need to check the resolver state because we can be called safely
     at any time and we always do the same thing. */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `caller`

```
 * (using curl_multi_fdset()) wants to get our fd_set setup and we are talking
 * with ares. The caller must make sure that this function is only call...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `calloc`

```

  res = calloc(1, sizeof(struct thread_data) + namelen);
  if(res) {
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `came`

```
         pending responses. Even though it is typical that this resolved
         request came back quickly, that needn't be the case. It might be tha...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `can`

```

     if c-ares >= 1.24.0, user can set the timeout via /etc/resolv.conf to
     overwrite c-ares' timeout.
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `cancel`

```
 */
void Curl_resolver_cancel(struct Curl_easy *data)
{
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `cancelling`

```
          requests), local or network conditions, non-definitive server
          responses, or us cancelling the request. */
       && (status == ARE...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `cannot`

```
  if(result)
    /* close the connection, since we cannot return failure here without
       cleaning up this connection properly. */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `case`

```
      /* Right now, there can only be up to two parallel queries, so do not
         bother handling any other cases. */
      DEBUGASSERT(res->num_pe...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `cases`

```
      /* Right now, there can only be up to two parallel queries, so do not
         bother handling any other cases. */
      DEBUGASSERT(res->num_pe...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `cause`

```
{
  /* We do not need to check the resolver state because we can be called safely
     at any time and we always do the same thing. */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `changes`

```
   * So, just return OK if none are configured and do not actually make
   * any changes to c-ares. This lets c-ares use its defaults, which
   * it g...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `channel`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Fills the passed pointer by the initialized ares_channel.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `char`

```
#endif
  char hostname[1];
};
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `check`

```
{
  /* We do not need to check the resolver state because we can be called safely
     at any time and we always do the same thing. */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `checked`

```
#ifndef HAVE_CARES_GETADDRINFO
  /* Now that we have checked for any last minute results above, see if there
     are any responses still pending when...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `cleaning`

```
    /* close the connection, since we cannot return failure here without
       cleaning up this connection properly. */
    connclose(data->conn, "c-...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `cleans`

```
/*
 * destroy_async_data() cleans up async resolver data.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `cleanup`

```
/*
 * Curl_resolver_global_cleanup()
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `clear`

```
  DEBUGASSERT(entry);
  *entry = NULL; /* clear on entry */

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `close`

```
    DEBUGASSERT(easy);
    Curl_multi_closed(easy, socket_fd);
  }
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `compatible`

```
 * ares2addr() converts an address list provided by c-ares to an internal
 * libcurl compatible list
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `complementary`

```
    /* If there are responses still pending, we presume they must be the
       complementary IPv4 or IPv6 lookups that we started in parallel in
    ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `complete`

```

   See query_completed_cb() for an explanation of how this is used.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `completed`

```

   See query_completed_cb() for an explanation of how this is used.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `completing`

```
         request came back quickly, that needn't be the case. It might be that
         this completing request did not get a result from the first DN...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `compound_results`

```
/* Connects results to the list */
static void compound_results(struct thread_data *res,
                             struct Curl_addrinfo *ai)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `conditions`

```
          either a result of bad input (which should affect all parallel
          requests), local or network conditions, non-definitive server
     ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `conf`

```

     if c-ares >= 1.24.0, user can set the timeout via /etc/resolv.conf to
     overwrite c-ares' timeout.
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `configured`

```
   * from ares library, which will cause any and all queries to fail.
   * So, just return OK if none are configured and do not actually make
   * any...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `conn`

```
#include "inet_pton.h"
#include "connect.h"
#include "select.h"
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `connclose`

```
    /* already expired! */
    connclose(data->conn, "Timed out before name resolve started");
    return CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `connect`

```
#include "inet_pton.h"
#include "connect.h"
#include "select.h"
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `connectdata`

```
 */
static void query_completed_cb(void *arg,  /* (struct connectdata *) */
                               int status,
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `connection`

```
/*
 * Cancel all possibly still on-going resolves for this connection.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `const`

```
         where one of the two types of queries is failing or timing out
         constantly, this will usually mean we wait a total of the default
   ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `constantly`

```
         where one of the two types of queries is failing or timing out
         constantly, this will usually mean we wait a total of the default
   ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `continue`

```
    else
      continue;

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `converts`

```
/*
 * ares2addr() converts an address list provided by c-ares to an internal
 * libcurl compatible list
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `could`

```

      /* it is possible that one of these parallel queries could succeed
         quickly, but the other could always fail or timeout (when we are
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `count`

```
    if(res->num_pending
       /* Only these c-ares status values count as "definitive" for these
          purposes. For example, ARES_ENODATA is wha...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `curl_easy_cleanup`

```
 *
 * Called from curl_easy_cleanup() -> Curl_close() to cleanup resolver
 * URL-state specific environment ('resolver' member of the UrlState
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `curl_easy_duphandle`

```
 *
 * Called from curl_easy_duphandle() to duplicate resolver URL-state specific
 * environment ('resolver' member of the UrlState structure). Duplica...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `curl_easy_init`

```
 *
 * Called from curl_easy_init() -> Curl_open() to initialize resolver
 * URL-state specific environment ('resolver' member of the UrlState
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `curl_global_cleanup`

```
 *
 * Called from curl_global_cleanup() to destroy global resolver environment.
 * Deinitializes ares library.
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `curl_global_init`

```
 * Curl_resolver_global_init() - the generic low-level asynchronous name
 * resolve API. Called from curl_global_init() to initialize global resolver
...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `curl_multi_fdset`

```
 * Curl_resolver_getsock() is called when someone from the outside world
 * (using curl_multi_fdset()) wants to get our fd_set setup and we are talkin...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `curl_socket_t`

```
int Curl_resolver_getsock(struct Curl_easy *data,
                          curl_socket_t *socks)
{
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `curl_socklen_t`

```
    ca->ai_protocol  = ai->ai_protocol;
    ca->ai_addrlen   = (curl_socklen_t)ss_size;
    ca->ai_addr      = NULL;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `curltime`

```
#ifndef HAVE_CARES_GETADDRINFO
  struct curltime happy_eyeballs_dns_time; /* when this timer started, or 0 */
#endif
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `curlx_tvtoms`

```
                         &timebuf);
  milli = (long)curlx_tvtoms(timeout);
  if(milli == 0)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `currently`

```
 *
 * 1) Ask ares what sockets it currently plays with, then
 * 2) wait for the timeout period to check for action on ares' sockets.
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `cycle`

```
         the first place. Without modifying c-ares, we cannot know exactly
         where in its retry cycle we are. We could guess based on how much
...
```

[↑ Back to docs](asyn-ares_c_docs.md)


## D

### `DEBUGASSERT`

```
  if(!readable && !writable) {
    DEBUGASSERT(easy);
    Curl_multi_closed(easy, socket_fd);
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `DEBUGF`

```
  default:
    DEBUGF(infof(data, "bad servers set"));
    result = CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `DNS`

```
 */
#define HAPPY_EYEBALLS_DNS_TIMEOUT 5000

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Deinitializes`

```
 * Called from curl_global_cleanup() to destroy global resolver environment.
 * Deinitializes ares library.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Destroys`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Destroys the ares channel.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Duplicates`

```
 * Called from curl_easy_duphandle() to duplicate resolver URL-state specific
 * environment ('resolver' member of the UrlState structure). Duplicates...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `data`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `deduct`

```
      if(timediff <= 0)
        timeout -= 1; /* always deduct at least 1 */
      else if(timediff > timeout)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `default`

```

   This is intended to equal the c-ares default timeout. cURL always uses that
   default value. Unfortunately, c-ares does not expose its default ti...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `defaults`

```
   * So, just return OK if none are configured and do not actually make
   * any changes to c-ares. This lets c-ares use its defaults, which
   * it g...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `defer`

```
    /* when this ares handle is getting destroyed, the 'arg' pointer may not
       be valid so only defer it when we know the 'status' says its fine!...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `define`

```
 * And only for functions that fulfill the asynch resolver backend API
 * as defined in asyn.h, nothing else belongs in this file!
 ******************...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `defined`

```
 * And only for functions that fulfill the asynch resolver backend API
 * as defined in asyn.h, nothing else belongs in this file!
 ******************...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `definitive`

```
/* How long we are willing to wait for additional parallel responses after
   obtaining a "definitive" one. For old c-ares without getaddrinfo.

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `descriptors`

```
  else {
    /* move through the descriptors and ask for processing on them */
    for(i = 0; i < num; i++)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `destroy`

```
 *
 * Called from curl_global_cleanup() to destroy global resolver environment.
 * Deinitializes ares library.
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `destroy_async_data`

```

static void destroy_async_data(struct Curl_async *async);

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `destroyed`

```
  if(ARES_EDESTRUCTION == status)
    /* when this ares handle is getting destroyed, the 'arg' pointer may not
       be valid so only defer it when w...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `did`

```
#include <ares.h>
#include <ares_version.h> /* really old c-ares did not include this by
                             itself */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `different`

```
    /* copy each structure member individually, member ordering, */
    /* size, or padding might be different for each platform.    */

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `disabled`

```
  if((!local_ip4) || (local_ip4[0] == 0)) {
    a4.s_addr = 0; /* disabled: do not bind to a specific address */
  }
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `dns`

```
#ifndef HAVE_CARES_GETADDRINFO
  struct curltime happy_eyeballs_dns_time; /* when this timer started, or 0 */
#endif
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `documented`

```
   default value. Unfortunately, c-ares does not expose its default timeout in
   its API, but it is officially documented as 5 seconds.

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `does`

```
   This is intended to equal the c-ares default timeout. cURL always uses that
   default value. Unfortunately, c-ares does not expose its default tim...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `domain`

```
          purposes. For example, ARES_ENODATA is what we expect when there is
          no IPv6 entry for a domain name, and that is not a reason to g...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `done`

```

    if(result || data->state.async.done)
      break;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `downside`

```
         c-ares timeout (5 seconds) plus the round trip time for the successful
         request, which seems bearable. The downside is that c-ares mi...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `duplicate`

```
 *
 * Called from curl_easy_duphandle() to duplicate resolver URL-state specific
 * environment ('resolver' member of the UrlState structure). Duplica...
```

[↑ Back to docs](asyn-ares_c_docs.md)


## E

### `EAI_MEMORY`

```
    if(!ca) {
      error = EAI_MEMORY;
      break;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `EXPIRE_ASYNC_NAME`

```
    milli += 10;
  Curl_expire(data, milli, EXPIRE_ASYNC_NAME);

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `EXPIRE_HAPPY_EYEBALLS_DNS`

```
  /* Now that we have checked for any last minute results above, see if there
     are any responses still pending when the EXPIRE_HAPPY_EYEBALLS_DNS ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Even`

```
         addresses, or "no such domain"), we start a timeout for the remaining
         pending responses. Even though it is typical that this resolve...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Eyeballs`

```
       complementary IPv4 or IPv6 lookups that we started in parallel in
       Curl_resolver_getaddrinfo() (for Happy Eyeballs). If we have got a
   ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `each`

```
         timeout to prevent it. After all, we do not even know where in the
         c-ares retry cycle each request is.
      */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `easy`

```
{
  struct Curl_easy *easy = data;
  if(!readable && !writable) {
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `element`

```
    struct Curl_addrinfo *ca;
    /* ignore elements with unsupported address family, */
    /* settle family-specific sockaddr structure size.  */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `elements`

```
    struct Curl_addrinfo *ca;
    /* ignore elements with unsupported address family, */
    /* settle family-specific sockaddr structure size.  */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `else`

```
 * And only for functions that fulfill the asynch resolver backend API
 * as defined in asyn.h, nothing else belongs in this file!
 ******************...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `empty`

```

    /* if the return list is empty, this becomes the first element */
    if(!cafirst)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `enabled`

```
/***********************************************************************
 * Only for ares-enabled builds
 * And only for functions that fulfill the as...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `enough`

```
       second is left, otherwise just use 1000ms to make sure the progress
       callback gets called frequent enough */
    if(!tvp->tv_sec)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `entries`

```
  if(res->temp_ai && res->temp_ai->ai_family == PF_INET6) {
    /* We have results already, put the new IPv6 entries at the head of the
       list. *...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `entry`

```
CURLcode Curl_resolver_is_resolved(struct Curl_easy *data,
                                   struct Curl_dns_entry **dns)
{
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `environment`

```
 * resolve API. Called from curl_global_init() to initialize global resolver
 * environment. Initializes ares library.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `equal`

```

   This is intended to equal the c-ares default timeout. cURL always uses that
   default value. Unfortunately, c-ares does not expose its default ti...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `equivalent`

```
/*
 * We are equivalent to Curl_resolver_cancel() for the c-ares resolver. We
 * never block.
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `error`

```
  /* make sure that all other returns from this function should destroy the
     ares channel before returning error! */
}
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `errors`

```
 *
 * Returns normal CURLcode errors.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `etc`

```
  int num_pending; /* number of outstanding c-ares requests */
  struct Curl_addrinfo *temp_ai; /* intermediary result while fetching c-ares
         ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `even`

```
  for(i = 0; i < ARES_GETSOCK_MAXNUM; i++) {
    pfd[i].events = 0;
    pfd[i].revents = 0;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `events`

```
  for(i = 0; i < ARES_GETSOCK_MAXNUM; i++) {
    pfd[i].events = 0;
    pfd[i].revents = 0;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `exactly`

```
         could already be quite some time after we issued the DNS queries in
         the first place. Without modifying c-ares, we cannot know exactl...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `example`

```
       /* Only these c-ares status values count as "definitive" for these
          purposes. For example, ARES_ENODATA is what we expect when there i...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `expect`

```
       /* Only these c-ares status values count as "definitive" for these
          purposes. For example, ARES_ENODATA is what we expect when there i...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `expired`

```
  if(timeout < 0) {
    /* already expired! */
    connclose(data->conn, "Timed out before name resolve started");
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `expires`

```
     are any responses still pending when the EXPIRE_HAPPY_EYEBALLS_DNS timer
     expires. */
  if(res
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `explanation`

```

   See query_completed_cb() for an explanation of how this is used.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `expose`

```
   This is intended to equal the c-ares default timeout. cURL always uses that
   default value. Unfortunately, c-ares does not expose its default tim...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)


## F

### `FALSE`

```
    data->state.async.port = port;
    data->state.async.done = FALSE;   /* not done */
    data->state.async.status = 0;     /* clear */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Fills`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Fills the passed pointer by the initialized ares_channel.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `For`

```
/* How long we are willing to wait for additional parallel responses after
   obtaining a "definitive" one. For old c-ares without getaddrinfo.

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `fail`

```
  if(result)
    /* failure, so we cancel the ares operation */
    ares_cancel((ares_channel)data->state.async.resolver);
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `failed`

```
       cleaning up this connection properly. */
    connclose(data->conn, "c-ares resolve failed");

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `failing`

```
         response to arrive without being "too long". Even on a network
         where one of the two types of queries is failing or timing out
      ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `failure`

```
  if(result)
    /* failure, so we cancel the ares operation */
    ares_cancel((ares_channel)data->state.async.resolver);
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `family`

```
#ifdef USE_IPV6 /* CURLRES_IPV6 */
  if(res->temp_ai && res->temp_ai->ai_family == PF_INET6) {
    /* We have results already, put the new IPv6 entrie...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `fd_set`

```
 * Curl_resolver_getsock() is called when someone from the outside world
 * (using curl_multi_fdset()) wants to get our fd_set setup and we are talkin...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `fetching`

```
  int num_pending; /* number of outstanding c-ares requests */
  struct Curl_addrinfo *temp_ai; /* intermediary result while fetching c-ares
         ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `fine`

```
 * And only for functions that fulfill the asynch resolver backend API
 * as defined in asyn.h, nothing else belongs in this file!
 ******************...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `finish`

```
 *
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `fire`

```

    /* Cancel the raw c-ares request, which will fire query_completed_cb() with
       ARES_ECANCELLED synchronously for all pending responses. This ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `first`

```
         request came back quickly, that needn't be the case. It might be that
         this completing request did not get a result from the first DN...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `flags`

```

    ca->ai_flags     = ai->ai_flags;
    ca->ai_family    = ai->ai_family;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `for`

```
/***********************************************************************
 * Only for ares-enabled builds
 * And only for functions that fulfill the as...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `fourth`

```
 * Returns name information about the given hostname and port number. If
 * successful, the 'hostent' is returned and the fourth argument will point t...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `free`

```
      if(res->temp_ai) {
        Curl_freeaddrinfo(res->temp_ai);
        res->temp_ai = NULL;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `freed`

```
 * successful, the 'hostent' is returned and the fourth argument will point to
 * memory we need to free after use. That memory *MUST* be freed with
 ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `frequent`

```
       second is left, otherwise just use 1000ms to make sure the progress
       callback gets called frequent enough */
    if(!tvp->tv_sec)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `from`

```
 * Curl_resolver_global_init() - the generic low-level asynchronous name
 * resolve API. Called from curl_global_init() to initialize global resolver
...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `fulfill`

```
 * Only for ares-enabled builds
 * And only for functions that fulfill the asynch resolver backend API
 * as defined in asyn.h, nothing else belongs i...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `function`

```
 * Only for ares-enabled builds
 * And only for functions that fulfill the asynch resolver backend API
 * as defined in asyn.h, nothing else belongs i...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `functions`

```
 * Only for ares-enabled builds
 * And only for functions that fulfill the asynch resolver backend API
 * as defined in asyn.h, nothing else belongs i...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)


## G

### `generic`

```
/*
 * Curl_resolver_global_init() - the generic low-level asynchronous name
 * resolve API. Called from curl_global_init() to initialize global resolv...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `get`

```
#if ARES_VERSION >= 0x011000
/* 1.16.0 or later has ares_getaddrinfo */
#define HAVE_CARES_GETADDRINFO 1
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `getaddrinfo`

```
#if ARES_VERSION >= 0x011000
/* 1.16.0 or later has ares_getaddrinfo */
#define HAVE_CARES_GETADDRINFO 1
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `gets`

```
/*
 * Curl_resolver_getsock() is called when someone from the outside world
 * (using curl_multi_fdset()) wants to get our fd_set setup and we are tal...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `getservbyname`

```
      /* Since the service is a numerical one, set the hint flags
       * accordingly to save a call to getservbyname in inside C-Ares
       */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `getting`

```
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `give`

```
         time has gone by, but it does not really matter. Happy Eyeballs tells
         us that, given usable information in hand, we simply do not wa...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `given`

```
         time has gone by, but it does not really matter. Happy Eyeballs tells
         us that, given usable information in hand, we simply do not wa...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `global`

```
/*
 * Curl_resolver_global_init() - the generic low-level asynchronous name
 * resolve API. Called from curl_global_init() to initialize global resolv...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `going`

```
/*
 * Cancel all possibly still on-going resolves for this connection.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `gone`

```
         where in its retry cycle we are. We could guess based on how much
         time has gone by, but it does not really matter. Happy Eyeballs te...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `got`

```
       complementary IPv4 or IPv6 lookups that we started in parallel in
       Curl_resolver_getaddrinfo() (for Happy Eyeballs). If we have got a
   ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `guess`

```
         the first place. Without modifying c-ares, we cannot know exactly
         where in its retry cycle we are. We could guess based on how much
...
```

[↑ Back to docs](asyn-ares_c_docs.md)


## H

### `HAPPY_EYEBALLS_DNS_TIMEOUT`

```
 */
#define HAPPY_EYEBALLS_DNS_TIMEOUT 5000

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `HAVE_CARES_CALLBACK_TIMEOUTS`

```
/* c-ares 1.5.0 or later, the callback proto is modified */
#define HAVE_CARES_CALLBACK_TIMEOUTS 1
#endif
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `HAVE_CARES_GETADDRINFO`

```
/* 1.16.0 or later has ares_getaddrinfo */
#define HAVE_CARES_GETADDRINFO 1
#endif
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `HAVE_CARES_IPV6`

```
/* IPv6 supported since 1.6.1 */
#define HAVE_CARES_IPV6 1
#endif
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `HAVE_CARES_LOCAL_DEV`

```
#define HAVE_CARES_SERVERS_CSV 1
#define HAVE_CARES_LOCAL_DEV 1
#define HAVE_CARES_SET_LOCAL 1
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `HAVE_CARES_PORTS_CSV`

```
#if ARES_VERSION >= 0x010b00
#define HAVE_CARES_PORTS_CSV 1
#endif
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `HAVE_CARES_SERVERS_CSV`

```
#if ARES_VERSION >= 0x010704
#define HAVE_CARES_SERVERS_CSV 1
#define HAVE_CARES_LOCAL_DEV 1
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `HAVE_CARES_SET_LOCAL`

```
#define HAVE_CARES_LOCAL_DEV 1
#define HAVE_CARES_SET_LOCAL 1
#endif
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `HAVE_NETINET_IN_H`

```
#include <limits.h>
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Happy`

```
       complementary IPv4 or IPv6 lookups that we started in parallel in
       Curl_resolver_getaddrinfo() (for Happy Eyeballs). If we have got a
   ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `How`

```

/* How long we are willing to wait for additional parallel responses after
   obtaining a "definitive" one. For old c-ares without getaddrinfo.
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `hand`

```
/*
 * Curl_resolver_duphandle()
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `handle`

```
/*
 * Curl_resolver_duphandle()
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `handling`

```
      /* Right now, there can only be up to two parallel queries, so do not
         bother handling any other cases. */
      DEBUGASSERT(res->num_pe...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `hang`

```
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `happy_eyeballs_dns_time`

```
#ifndef HAVE_CARES_GETADDRINFO
  struct curltime happy_eyeballs_dns_time; /* when this timer started, or 0 */
#endif
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `has`

```
#include "hostip.h"
#include "hash.h"
#include "share.h"
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `hash`

```
#include "hostip.h"
#include "hash.h"
#include "share.h"
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `head`

```
  if(res->temp_ai && res->temp_ai->ai_family == PF_INET6) {
    /* We have results already, put the new IPv6 entries at the head of the
       list. *...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `here`

```
  if(!nfds)
    /* Call ares_process() unconditionally here, even if we simply timed out
       above, as otherwise the ares name resolve will not tim...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `hint`

```
    {
      struct ares_addrinfo_hints hints;
      char service[12];
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `hints`

```
    {
      struct ares_addrinfo_hints hints;
      char service[12];
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `host`

```
#include "sendf.h"
#include "hostip.h"
#include "hash.h"
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `hostent`

```
#endif
                               struct hostent *hostent)
{
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `hostip`

```
#include "sendf.h"
#include "hostip.h"
#include "hash.h"
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `hostname`

```
#endif
  char hostname[1];
};
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `how`

```

   See query_completed_cb() for an explanation of how this is used.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)


## I

### `INET6_ADDRSTRLEN`

```
#if defined(HAVE_CARES_SET_LOCAL) && defined(USE_IPV6)
  unsigned char a6[INET6_ADDRSTRLEN];

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `INT_MAX`

```

#if TIMEDIFF_T_MAX > INT_MAX
    itimeout = (timeout > INT_MAX) ? INT_MAX : (int)timeout;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `IPv4`

```
    /* If there are responses still pending, we presume they must be the
       complementary IPv4 or IPv6 lookups that we started in parallel in
    ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `IPv6`

```
#if ARES_VERSION >= 0x010601
/* IPv6 supported since 1.6.1 */
#define HAVE_CARES_IPV6 1
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Initializes`

```
 * resolve API. Called from curl_global_init() to initialize global resolver
 * environment. Initializes ares library.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ifdef`

```

#ifdef CURLRES_ARES

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ifndef`

```
  int last_status;
#ifndef HAVE_CARES_GETADDRINFO
  struct curltime happy_eyeballs_dns_time; /* when this timer started, or 0 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ignore`

```
#ifdef HAVE_CARES_CALLBACK_TIMEOUTS
  (void)timeouts; /* ignored */
#endif
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ignored`

```
#ifdef HAVE_CARES_CALLBACK_TIMEOUTS
  (void)timeouts; /* ignored */
#endif
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `in_addr`

```
#ifdef HAVE_CARES_SET_LOCAL
  struct in_addr a4;

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `individually`

```

    /* copy each structure member individually, member ordering, */
    /* size, or padding might be different for each platform.    */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `inet_pton`

```
#include "multiif.h"
#include "inet_pton.h"
#include "connect.h"
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `info`

```
#if ARES_VERSION >= 0x011000
/* 1.16.0 or later has ares_getaddrinfo */
#define HAVE_CARES_GETADDRINFO 1
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `infof`

```
  default:
    DEBUGF(infof(data, "bad servers set"));
    result = CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `information`

```
         time has gone by, but it does not really matter. Happy Eyeballs tells
         us that, given usable information in hand, we simply do not wa...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `initial`

```
 * Curl_resolver_global_init() - the generic low-level asynchronous name
 * resolve API. Called from curl_global_init() to initialize global resolver
...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `initialize`

```
 * Curl_resolver_global_init() - the generic low-level asynchronous name
 * resolve API. Called from curl_global_init() to initialize global resolver
...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `initialized`

```
 * URL-state specific environment ('resolver' member of the UrlState
 * structure). Fills the passed pointer by the initialized ares_channel.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `initiated`

```
 * ares_query_completed_cb() is the callback that ares will call when
 * the host query initiated by ares_gethostbyname() from Curl_getaddrinfo(),
 * ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `input`

```
          aggressive in our timeouts for the other response. Other errors are
          either a result of bad input (which should affect all parallel...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `inside`

```
      /* Since the service is a numerical one, set the hint flags
       * accordingly to save a call to getservbyname in inside C-Ares
       */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `instance`

```
   * any changes to c-ares. This lets c-ares use its defaults, which
   * it gets from the OS (for instance from /etc/resolv.conf on Linux).
   */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `instead`

```
  /*
   * it would be better to call ares_dup instead, but right now
   * it is not possible to set 'sock_state_cb_data' outside of
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `intended`

```

   This is intended to equal the c-ares default timeout. cURL always uses that
   default value. Unfortunately, c-ares does not expose its default ti...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `interf`

```
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `interface`

```
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `intermediary`

```
  int num_pending; /* number of outstanding c-ares requests */
  struct Curl_addrinfo *temp_ai; /* intermediary result while fetching c-ares
         ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `internal`

```
/*
 * ares2addr() converts an address list provided by c-ares to an internal
 * libcurl compatible list
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `ip_version`

```
#ifdef CURLRES_IPV6
      if((data->conn->ip_version != CURL_IPRESOLVE_V4) &&
         Curl_ipv6works(data)) {
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `issue`

```
         server or even the first round of the whole DNS server pool. So it
         could already be quite some time after we issued the DNS queries ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `issued`

```
         server or even the first round of the whole DNS server pool. So it
         could already be quite some time after we issued the DNS queries ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `itimeout`

```
    struct timeval *tvp, tv, store;
    int itimeout;
    timediff_t timeout_ms;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `its`

```

#include <limits.h>
#ifdef HAVE_NETINET_IN_H
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `itself`

```
#include <ares_version.h> /* really old c-ares did not include this by
                             itself */

```

[↑ Back to docs](asyn-ares_c_docs.md)


## J

### `just`

```
    /* use the timeout period ares returned to us above if less than one
       second is left, otherwise just use 1000ms to make sure the progress
  ...
```

[↑ Back to docs](asyn-ares_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `know`

```
    /* when this ares handle is getting destroyed, the 'arg' pointer may not
       be valid so only defer it when we know the 'status' says its fine!...
```

[↑ Back to docs](asyn-ares_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Linux`

```
   * any changes to c-ares. This lets c-ares use its defaults, which
   * it gets from the OS (for instance from /etc/resolv.conf on Linux).
   */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `last_status`

```
                                    parts */
  int last_status;
#ifndef HAVE_CARES_GETADDRINFO
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `later`

```
#if ARES_VERSION >= 0x010500
/* c-ares 1.5.0 or later, the callback proto is modified */
#define HAVE_CARES_CALLBACK_TIMEOUTS 1
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `least`

```
      if(timediff <= 0)
        timeout -= 1; /* always deduct at least 1 */
      else if(timediff > timeout)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `leave`

```
       ARES_ECANCELLED synchronously for all pending responses. This will
       leave us with res->num_pending == 0, which is perfect for the next
  ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `left`

```

  timeout = Curl_timeleft(data, &now, TRUE);
  if(timeout < 0) {
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `less`

```

    /* use the timeout period ares returned to us above if less than one
       second is left, otherwise just use 1000ms to make sure the progress
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `lets`

```
   * So, just return OK if none are configured and do not actually make
   * any changes to c-ares. This lets c-ares use its defaults, which
   * it g...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `level`

```
/*
 * Curl_resolver_global_init() - the generic low-level asynchronous name
 * resolve API. Called from curl_global_init() to initialize global resolv...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `libcurl`

```
 * ares2addr() converts an address list provided by c-ares to an internal
 * libcurl compatible list
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `library`

```
 * resolve API. Called from curl_global_init() to initialize global resolver
 * environment. Initializes ares library.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `limits`

```

#include <limits.h>
#ifdef HAVE_NETINET_IN_H
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `list`

```

/* Connects results to the list */
static void compound_results(struct thread_data *res,
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `local`

```
          either a result of bad input (which should affect all parallel
          requests), local or network conditions, non-definitive server
     ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `local_ip4`

```

CURLcode Curl_set_dns_local_ip4(struct Curl_easy *data,
                                const char *local_ip4)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `local_ip6`

```

CURLcode Curl_set_dns_local_ip6(struct Curl_easy *data,
                                const char *local_ip6)
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `long`

```
 * And only for functions that fulfill the asynch resolver backend API
 * as defined in asyn.h, nothing else belongs in this file!
 ******************...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `longer`

```
         >= HAPPY_EYEBALLS_DNS_TIMEOUT)) {
    /* Remember that the EXPIRE_HAPPY_EYEBALLS_DNS timer is no longer
       running. */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `lookup`

```

  /* Operation complete, if the lookup was successful we now have the entry
     in the cache. */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `lookups`

```
    /* If there are responses still pending, we presume they must be the
       complementary IPv4 or IPv6 lookups that we started in parallel in
    ...
```

[↑ Back to docs](asyn-ares_c_docs.md)


## M

### `MAX_SOCKSPEREASYHANDLE`

```
  int max = ares_getsock((ares_channel)data->state.async.resolver,
                         (ares_socket_t *)socks, MAX_SOCKSPEREASYHANDLE);

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `MUST`

```
 *
 * 'entry' MUST be non-NULL.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)


## N

### `NULL`

```
        Curl_freeaddrinfo(res->temp_ai);
        res->temp_ai = NULL;
      }
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Now`

```
#ifndef HAVE_CARES_GETADDRINFO
  /* Now that we have checked for any last minute results above, see if there
     are any responses still pending when...
```

[↑ Back to docs](asyn-ares_c_docs.md)


## O

### `Only`

```
/***********************************************************************
 * Only for ares-enabled builds
 * And only for functions that fulfill the as...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Operation`

```

  /* Operation complete, if the lookup was successful we now have the entry
     in the cache. */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Other`

```
          no IPv6 entry for a domain name, and that is not a reason to get more
          aggressive in our timeouts for the other response. Other err...
```

[↑ Back to docs](asyn-ares_c_docs.md)


## P

### `PF_INET`

```
#ifdef USE_IPV6 /* CURLRES_IPV6 */
  if(res->temp_ai && res->temp_ai->ai_family == PF_INET6) {
    /* We have results already, put the new IPv6 entrie...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `PF_INET6`

```
#ifdef USE_IPV6 /* CURLRES_IPV6 */
  if(res->temp_ai && res->temp_ai->ai_family == PF_INET6) {
    /* We have results already, put the new IPv6 entrie...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `PF_UNSPEC`

```
        else
          pf = PF_UNSPEC;
      }
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `POLLIN`

```
      pfd[i].fd = socks[i];
      pfd[i].events |= POLLRDNORM|POLLIN;
    }
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `POLLOUT`

```
      pfd[i].fd = socks[i];
      pfd[i].events |= POLLWRNORM|POLLOUT;
    }
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `POLLRDNORM`

```
      pfd[i].fd = socks[i];
      pfd[i].events |= POLLRDNORM|POLLIN;
    }
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `POLLWRNORM`

```
      pfd[i].fd = socks[i];
      pfd[i].events |= POLLWRNORM|POLLOUT;
    }
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](asyn-ares_c_docs.md)


## R

### `Remember`

```
         >= HAPPY_EYEBALLS_DNS_TIMEOUT)) {
    /* Remember that the EXPIRE_HAPPY_EYEBALLS_DNS timer is no longer
       running. */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Returns`

```
 *
 * Returns: sockets-in-use-bitmap
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Right`

```
       && (status == ARES_SUCCESS || status == ARES_ENOTFOUND)) {
      /* Right now, there can only be up to two parallel queries, so do not
        ...
```

[↑ Back to docs](asyn-ares_c_docs.md)


## S

### `SOCK_DGRAM`

```
      hints.ai_socktype = (data->conn->transport == TRNSPRT_TCP)?
        SOCK_STREAM : SOCK_DGRAM;
      /* Since the service is a numerical one, set...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `SOCK_STREAM`

```
      hints.ai_socktype = (data->conn->transport == TRNSPRT_TCP)?
        SOCK_STREAM : SOCK_DGRAM;
      /* Since the service is a numerical one, set...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `See`

```

   See query_completed_cb() for an explanation of how this is used.
 */
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Since`

```
        SOCK_STREAM : SOCK_DGRAM;
      /* Since the service is a numerical one, set the hint flags
       * accordingly to save a call to getservbyna...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](asyn-ares_c_docs.md)


## T

### `TIMEDIFF_T_MAX`

```

#if TIMEDIFF_T_MAX > INT_MAX
    itimeout = (timeout > INT_MAX) ? INT_MAX : (int)timeout;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `TRNSPRT_TCP`

```
      hints.ai_family = pf;
      hints.ai_socktype = (data->conn->transport == TRNSPRT_TCP)?
        SOCK_STREAM : SOCK_DGRAM;
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `TRUE`

```

  timeout = Curl_timeleft(data, &now, TRUE);
  if(timeout < 0) {
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `That`

```
         We simply wait an additional amount of time equal to the default
         c-ares query timeout. That is enough time for a typical parallel
  ...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Timed`

```
    /* already expired! */
    connclose(data->conn, "Timed out before name resolve started");
    return CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](asyn-ares_c_docs.md)


## U

### `URL`

```

#ifdef CURLRES_ARES

```

[↑ Back to docs](asyn-ares_c_docs.md)

### `USE_IPV6`

```

#ifdef USE_IPV6 /* CURLRES_IPV6 */
  if(res->temp_ai && res->temp_ai->ai_family == PF_INET6) {
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Unfortunately`

```
   This is intended to equal the c-ares default timeout. cURL always uses that
   default value. Unfortunately, c-ares does not expose its default tim...
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `UrlState`

```
 * Called from curl_easy_init() -> Curl_open() to initialize resolver
 * URL-state specific environment ('resolver' member of the UrlState
 * structur...
```

[↑ Back to docs](asyn-ares_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Wait`

```
 *
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Waits`

```
 *
 * Waits for a resolve to finish. This function should be avoided since using
 * this risk getting the multi interface to "hang".
```

[↑ Back to docs](asyn-ares_c_docs.md)

### `Without`

```
         could already be quite some time after we issued the DNS queries in
         the first place. Without modifying c-ares, we cannot know exactl...
```

[↑ Back to docs](asyn-ares_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](asyn-ares_c_docs.md)


## _

### `_too_`

```
         fulfill it successfully. But, to align with the philosophy of Happy
         Eyeballs, we do not want to wait _too_ long or users will think
...
```

[↑ Back to docs](asyn-ares_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
