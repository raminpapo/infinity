# Keywords Index: select.c

**Source:** `third_party/curl/lib/select.c`
**Total Keywords:** 388

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](select_c_docs.md)

### `Any`

```

    Any two of the parameters, readfds, writefds, or exceptfds, can be
    given as null. At least one must be non-null, and any non-null
```

[↑ Back to docs](select_c_docs.md)

### `Avoid`

```

  /* Avoid initial timestamp, avoid Curl_now() call, when elapsed
     time in this function does not need to be measured. This happens
```

[↑ Back to docs](select_c_docs.md)

### `about`

```
     Note also that WinSock ignores the first argument, so we do not worry
     about the fact that maxfd is computed incorrectly with WinSock (since
...
```

[↑ Back to docs](select_c_docs.md)

### `accuracy`

```
 * zero or negative timeout value will return immediately.
 * Timeout resolution, accuracy, as well as maximum supported
 * value is system dependent,...
```

[↑ Back to docs](select_c_docs.md)

### `action`

```
 *    0 = timeout
 *    [bitmask] = action as described below
 *
```

[↑ Back to docs](select_c_docs.md)

### `actions`

```
    short events = 0;
    if(ps->actions[i] & CURL_POLL_IN)
      events |= POLLIN;
```

[↑ Back to docs](select_c_docs.md)

### `add`

```

static CURLcode cpfds_add_sock(struct curl_pollfds *cpfds,
                               curl_socket_t sock, short events, bool fold)
```

[↑ Back to docs](select_c_docs.md)

### `aid`

```
/*
 * This is a wrapper around select() to aid in Windows compatibility.
 * A negative timeout value makes this function wait indefinitely,
```

[↑ Back to docs](select_c_docs.md)

### `all`

```
 * socket descriptor in a not null file descriptor set to work.
 * Waiting indefinitely with this function is not allowed, a
 * zero or negative timeo...
```

[↑ Back to docs](select_c_docs.md)

### `allocated_pfds`

```
  DEBUGASSERT(cpfds);
  if(cpfds->allocated_pfds) {
    free(cpfds->pfds);
```

[↑ Back to docs](select_c_docs.md)

### `allowed`

```
 * socket descriptor in a not null file descriptor set to work.
 * Waiting indefinitely with this function is not allowed, a
 * zero or negative timeo...
```

[↑ Back to docs](select_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](select_c_docs.md)

### `amount`

```
/*
 * Internal function used for waiting a specific amount of ms
 * in Curl_socket_check() and Curl_poll() when no file descriptor
```

[↑ Back to docs](select_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_c_docs.md)

### `any`

```
    Any two of the parameters, readfds, writefds, or exceptfds, can be
    given as null. At least one must be non-null, and any non-null
    descript...
```

[↑ Back to docs](select_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_c_docs.md)

### `argument`

```
  /*
     Note also that WinSock ignores the first argument, so we do not worry
     about the fact that maxfd is computed incorrectly with WinSock (s...
```

[↑ Back to docs](select_c_docs.md)

### `around`

```
/*
 * This is a wrapper around select() to aid in Windows compatibility.
 * A negative timeout value makes this function wait indefinitely,
```

[↑ Back to docs](select_c_docs.md)

### `ask`

```
    It is unclear why WinSock does not just handle this for us instead of
    calling this an error. Luckily, with WinSock, we can _also_ ask how
    ...
```

[↑ Back to docs](select_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](select_c_docs.md)

### `avoid`

```
 * Wait for read or write events on a set of file descriptors. It uses poll()
 * when a fine poll() is available, in order to avoid limits with FD_SET...
```

[↑ Back to docs](select_c_docs.md)


## B

### `But`

```
  /* WinSock select() must not be called with an fd_set that contains zero
    fd flags, or it will return WSAEINVAL. But, it also cannot be called
  ...
```

[↑ Back to docs](select_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](select_c_docs.md)

### `because`

```
    timeout_ms = ULONG_MAX-1;
    /* do not use ULONG_MAX, because that is equal to INFINITE */
#endif
```

[↑ Back to docs](select_c_docs.md)

### `beforehand`

```
    calling this an error. Luckily, with WinSock, we can _also_ ask how
    many bits are set on an fd_set. So, let's just check it beforehand.
  */
```

[↑ Back to docs](select_c_docs.md)

### `being`

```
 * in Curl_socket_check() and Curl_poll() when no file descriptor
 * is provided to wait on, just being used to delay execution.
 * WinSock select() a...
```

[↑ Back to docs](select_c_docs.md)

### `below`

```
#ifdef USE_WINSOCK
  /* WinSock select() cannot handle zero events. See the comment below. */
  if((!fds_read || fds_read->fd_count == 0) &&
```

[↑ Back to docs](select_c_docs.md)

### `bitmask`

```
 *    0 = timeout
 *    [bitmask] = action as described below
 *
```

[↑ Back to docs](select_c_docs.md)

### `bits`

```
    calling this an error. Luckily, with WinSock, we can _also_ ask how
    many bits are set on an fd_set. So, let's just check it beforehand.
  */
```

[↑ Back to docs](select_c_docs.md)

### `blocking`

```
     when function is called with a zero timeout or a negative timeout
     value indicating a blocking call should be performed. */

```

[↑ Back to docs](select_c_docs.md)

### `bool`

```
#endif
  bool fds_none = TRUE;
  unsigned int i;
```

[↑ Back to docs](select_c_docs.md)

### `break`

```
        fds_none = FALSE;
        break;
      }
```

[↑ Back to docs](select_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_c_docs.md)

### `CURLE_OK`

```
  cpfds->allocated_pfds = TRUE;
  return CURLE_OK;
}
```

[↑ Back to docs](select_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!new_fds)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](select_c_docs.md)

### `CURL_CSELECT_ERR`

```
 * CURL_CSELECT_OUT - write socket is writable
 * CURL_CSELECT_ERR - an error condition occurred
 */
```

[↑ Back to docs](select_c_docs.md)

### `CURL_CSELECT_IN`

```
 *
 * CURL_CSELECT_IN - first socket is readable
 * CURL_CSELECT_IN2 - second socket is readable
```

[↑ Back to docs](select_c_docs.md)

### `CURL_CSELECT_IN2`

```
 * CURL_CSELECT_IN - first socket is readable
 * CURL_CSELECT_IN2 - second socket is readable
 * CURL_CSELECT_OUT - write socket is writable
```

[↑ Back to docs](select_c_docs.md)

### `CURL_CSELECT_OUT`

```
 * CURL_CSELECT_IN2 - second socket is readable
 * CURL_CSELECT_OUT - write socket is writable
 * CURL_CSELECT_ERR - an error condition occurred
```

[↑ Back to docs](select_c_docs.md)

### `CURL_POLL_IN`

```
    short events = 0;
    if(ps->actions[i] & CURL_POLL_IN)
      events |= POLLIN;
```

[↑ Back to docs](select_c_docs.md)

### `CURL_POLL_OUT`

```
      events |= POLLIN;
    if(ps->actions[i] & CURL_POLL_OUT)
      events |= POLLOUT;
```

[↑ Back to docs](select_c_docs.md)

### `CURL_SOCKET_BAD`

```

  if((readfd0 == CURL_SOCKET_BAD) && (readfd1 == CURL_SOCKET_BAD) &&
     (writefd == CURL_SOCKET_BAD)) {
```

[↑ Back to docs](select_c_docs.md)

### `CURL_WAIT_POLLIN`

```
    if(ps->actions[i] & CURL_POLL_IN)
      events |= CURL_WAIT_POLLIN;
    if(ps->actions[i] & CURL_POLL_OUT)
```

[↑ Back to docs](select_c_docs.md)

### `CURL_WAIT_POLLOUT`

```
    if(ps->actions[i] & CURL_POLL_OUT)
      events |= CURL_WAIT_POLLOUT;
    if(events) {
```

[↑ Back to docs](select_c_docs.md)

### `CURLcode`

```

static CURLcode cpfds_increase(struct curl_pollfds *cpfds, unsigned int inc)
{
```

[↑ Back to docs](select_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](select_c_docs.md)

### `Curl_now`

```

  /* Avoid initial timestamp, avoid Curl_now() call, when elapsed
     time in this function does not need to be measured. This happens
```

[↑ Back to docs](select_c_docs.md)

### `Curl_poll`

```
 * Internal function used for waiting a specific amount of ms
 * in Curl_socket_check() and Curl_poll() when no file descriptor
 * is provided to wait...
```

[↑ Back to docs](select_c_docs.md)

### `Curl_pollfds_add_ps`

```

CURLcode Curl_pollfds_add_ps(struct curl_pollfds *cpfds,
                             struct easy_pollset *ps)
```

[↑ Back to docs](select_c_docs.md)

### `Curl_pollfds_add_sock`

```

CURLcode Curl_pollfds_add_sock(struct curl_pollfds *cpfds,
                               curl_socket_t sock, short events)
```

[↑ Back to docs](select_c_docs.md)

### `Curl_pollfds_cleanup`

```

void Curl_pollfds_cleanup(struct curl_pollfds *cpfds)
{
```

[↑ Back to docs](select_c_docs.md)

### `Curl_pollfds_init`

```

void Curl_pollfds_init(struct curl_pollfds *cpfds,
                       struct pollfd *static_pfds,
```

[↑ Back to docs](select_c_docs.md)

### `Curl_socket_check`

```
 * Internal function used for waiting a specific amount of ms
 * in Curl_socket_check() and Curl_poll() when no file descriptor
 * is provided to wait...
```

[↑ Back to docs](select_c_docs.md)

### `Curl_wait_ms`

```
 */
int Curl_wait_ms(timediff_t timeout_ms)
{
```

[↑ Back to docs](select_c_docs.md)

### `Curl_waitfds_add_ps`

```

CURLcode Curl_waitfds_add_ps(struct curl_waitfds *cwfds,
                             struct easy_pollset *ps)
```

[↑ Back to docs](select_c_docs.md)

### `Curl_waitfds_init`

```

void Curl_waitfds_init(struct curl_waitfds *cwfds,
                       struct curl_waitfd *static_wfds,
```

[↑ Back to docs](select_c_docs.md)

### `call`

```
 * Return values:
 *   -1 = system call error, or invalid timeout value
 *    0 = specified timeout has elapsed, or interrupted
```

[↑ Back to docs](select_c_docs.md)

### `called`

```
#ifdef USE_WINSOCK
  /* WinSock select() must not be called with an fd_set that contains zero
    fd flags, or it will return WSAEINVAL. But, it also ...
```

[↑ Back to docs](select_c_docs.md)

### `calling`

```
    It is unclear why WinSock does not just handle this for us instead of
    calling this an error. Luckily, with WinSock, we can _also_ ask how
    ...
```

[↑ Back to docs](select_c_docs.md)

### `calloc`

```

  new_fds = calloc(new_count, sizeof(struct pollfd));
  if(!new_fds)
```

[↑ Back to docs](select_c_docs.md)

### `can`

```
#if !defined(HAVE_SELECT) && !defined(HAVE_POLL_FINE)
#error "We cannot compile without select() or poll() support."
#endif
```

[↑ Back to docs](select_c_docs.md)

### `cannot`

```
#if !defined(HAVE_SELECT) && !defined(HAVE_POLL_FINE)
#error "We cannot compile without select() or poll() support."
#endif
```

[↑ Back to docs](select_c_docs.md)

### `cases`

```
     about the fact that maxfd is computed incorrectly with WinSock (since
     curl_socket_t is unsigned in such cases and thus -1 is the largest
   ...
```

[↑ Back to docs](select_c_docs.md)

### `check`

```
 * Internal function used for waiting a specific amount of ms
 * in Curl_socket_check() and Curl_poll() when no file descriptor
 * is provided to wait...
```

[↑ Back to docs](select_c_docs.md)

### `comment`

```
#ifdef USE_WINSOCK
  /* WinSock select() cannot handle zero events. See the comment below. */
  if((!fds_read || fds_read->fd_count == 0) &&
```

[↑ Back to docs](select_c_docs.md)

### `compatibility`

```
/*
 * This is a wrapper around select() to aid in Windows compatibility.
 * A negative timeout value makes this function wait indefinitely,
```

[↑ Back to docs](select_c_docs.md)

### `compile`

```
#if !defined(HAVE_SELECT) && !defined(HAVE_POLL_FINE)
#error "We cannot compile without select() or poll() support."
#endif
```

[↑ Back to docs](select_c_docs.md)

### `computed`

```
     Note also that WinSock ignores the first argument, so we do not worry
     about the fact that maxfd is computed incorrectly with WinSock (since
...
```

[↑ Back to docs](select_c_docs.md)

### `condition`

```
 * CURL_CSELECT_OUT - write socket is writable
 * CURL_CSELECT_ERR - an error condition occurred
 */
```

[↑ Back to docs](select_c_docs.md)

### `connect`

```
#include "urldata.h"
#include "connect.h"
#include "select.h"
```

[↑ Back to docs](select_c_docs.md)

### `contain`

```
#ifdef USE_WINSOCK
  /* WinSock select() must not be called with an fd_set that contains zero
    fd flags, or it will return WSAEINVAL. But, it also ...
```

[↑ Back to docs](select_c_docs.md)

### `contains`

```
#ifdef USE_WINSOCK
  /* WinSock select() must not be called with an fd_set that contains zero
    fd flags, or it will return WSAEINVAL. But, it also ...
```

[↑ Back to docs](select_c_docs.md)

### `continue`

```
    if(ufds[i].fd == CURL_SOCKET_BAD)
      continue;
    if(ufds[i].revents & POLLHUP)
```

[↑ Back to docs](select_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](select_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](select_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](select_c_docs.md)

### `count`

```
  /* WinSock select() cannot handle zero events. See the comment below. */
  if((!fds_read || fds_read->fd_count == 0) &&
     (!fds_write || fds_writ...
```

[↑ Back to docs](select_c_docs.md)

### `cpfds`

```

void Curl_pollfds_init(struct curl_pollfds *cpfds,
                       struct pollfd *static_pfds,
```

[↑ Back to docs](select_c_docs.md)

### `cpfds_add_sock`

```

static CURLcode cpfds_add_sock(struct curl_pollfds *cpfds,
                               curl_socket_t sock, short events, bool fold)
```

[↑ Back to docs](select_c_docs.md)

### `cpfds_increase`

```

static CURLcode cpfds_increase(struct curl_pollfds *cpfds, unsigned int inc)
{
```

[↑ Back to docs](select_c_docs.md)

### `critical`

```
 * Timeout resolution, accuracy, as well as maximum supported
 * value is system dependent, neither factor is a critical issue
 * for the intended use...
```

[↑ Back to docs](select_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](select_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](select_c_docs.md)

### `curl_pollfds`

```

void Curl_pollfds_init(struct curl_pollfds *cpfds,
                       struct pollfd *static_pfds,
```

[↑ Back to docs](select_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](select_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](select_c_docs.md)

### `curl_socket_t`

```
 */
static int our_select(curl_socket_t maxfd,   /* highest socket number */
                      fd_set *fds_read,      /* sockets ready for reading...
```

[↑ Back to docs](select_c_docs.md)

### `curl_waitfd`

```

void Curl_waitfds_init(struct curl_waitfds *cwfds,
                       struct curl_waitfd *static_wfds,
```

[↑ Back to docs](select_c_docs.md)

### `curl_waitfds`

```

void Curl_waitfds_init(struct curl_waitfds *cwfds,
                       struct curl_waitfd *static_wfds,
```

[↑ Back to docs](select_c_docs.md)

### `curlx_mstotv`

```
    struct timeval pending_tv;
    r = select(0, NULL, NULL, NULL, curlx_mstotv(&pending_tv, timeout_ms));
  }
```

[↑ Back to docs](select_c_docs.md)

### `cwfds`

```

void Curl_waitfds_init(struct curl_waitfds *cwfds,
                       struct curl_waitfd *static_wfds,
```

[↑ Back to docs](select_c_docs.md)

### `cwfds_add_sock`

```

static CURLcode cwfds_add_sock(struct curl_waitfds *cwfds,
                               curl_socket_t sock, short events)
```

[↑ Back to docs](select_c_docs.md)


## D

### `DEBUGASSERT`

```
{
  DEBUGASSERT(cpfds);
  memset(cpfds, 0, sizeof(*cpfds));
```

[↑ Back to docs](select_c_docs.md)

### `DWORD`

```
#elif defined(_WIN32)
  /* prevent overflow, timeout_ms is typecast to ULONG/DWORD. */
#if TIMEDIFF_T_MAX >= ULONG_MAX
```

[↑ Back to docs](select_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](select_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](select_c_docs.md)

### `defined`

```
#include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#include <unistd.h>
```

[↑ Back to docs](select_c_docs.md)

### `delay`

```
#ifdef MSDOS
#include <dos.h>  /* delay() */
#endif
```

[↑ Back to docs](select_c_docs.md)

### `dependent`

```
 * Timeout resolution, accuracy, as well as maximum supported
 * value is system dependent, neither factor is a critical issue
 * for the intended use...
```

[↑ Back to docs](select_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_c_docs.md)

### `descriptor`

```
 * Internal function used for waiting a specific amount of ms
 * in Curl_socket_check() and Curl_poll() when no file descriptor
 * is provided to wait...
```

[↑ Back to docs](select_c_docs.md)

### `descriptors`

```
 *    0 = timeout
 *    N = number of signalled file descriptors
 */
```

[↑ Back to docs](select_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](select_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](select_c_docs.md)

### `documentation`

```
    fd flags, or it will return WSAEINVAL. But, it also cannot be called
    with no fd_sets at all!  From the documentation:

```

[↑ Back to docs](select_c_docs.md)

### `does`

```

    It is unclear why WinSock does not just handle this for us instead of
    calling this an error. Luckily, with WinSock, we can _also_ ask how
```

[↑ Back to docs](select_c_docs.md)

### `dos`

```
#ifdef MSDOS
#include <dos.h>  /* delay() */
#endif
```

[↑ Back to docs](select_c_docs.md)


## E

### `EINTR`

```
  if(r) {
    if((r == -1) && (SOCKERRNO == EINTR))
      /* make EINTR from select or poll not a "lethal" error */
```

[↑ Back to docs](select_c_docs.md)

### `EINVAL`

```
  if(timeout_ms < 0) {
    SET_SOCKERRNO(EINVAL);
    return -1;
```

[↑ Back to docs](select_c_docs.md)

### `easy_pollset`

```
CURLcode Curl_pollfds_add_ps(struct curl_pollfds *cpfds,
                             struct easy_pollset *ps)
{
```

[↑ Back to docs](select_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](select_c_docs.md)

### `elapsed`

```
 *   -1 = system call error, or invalid timeout value
 *    0 = specified timeout has elapsed, or interrupted
 */
```

[↑ Back to docs](select_c_docs.md)

### `elif`

```
#include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#include <unistd.h>
```

[↑ Back to docs](select_c_docs.md)

### `else`

```
  Sleep((ULONG)timeout_ms);
#else
#if defined(HAVE_POLL_FINE)
```

[↑ Back to docs](select_c_docs.md)

### `endif`

```
#include <unistd.h>
#endif

```

[↑ Back to docs](select_c_docs.md)

### `entry`

```
  }
  /* not folded, add new entry */
  if(cpfds->n >= cpfds->count) {
```

[↑ Back to docs](select_c_docs.md)

### `equal`

```
    timeout_ms = ULONG_MAX-1;
    /* do not use ULONG_MAX, because that is equal to INFINITE */
#endif
```

[↑ Back to docs](select_c_docs.md)

### `error`

```
#if !defined(HAVE_SELECT) && !defined(HAVE_POLL_FINE)
#error "We cannot compile without select() or poll() support."
#endif
```

[↑ Back to docs](select_c_docs.md)

### `errors`

```
                      fd_set *fds_write,     /* sockets ready for writing */
                      fd_set *fds_err,       /* sockets with errors */
  ...
```

[↑ Back to docs](select_c_docs.md)

### `events`

```
#ifdef USE_WINSOCK
  /* WinSock select() cannot handle zero events. See the comment below. */
  if((!fds_read || fds_read->fd_count == 0) &&
```

[↑ Back to docs](select_c_docs.md)

### `exceptfds`

```

    Any two of the parameters, readfds, writefds, or exceptfds, can be
    given as null. At least one must be non-null, and any non-null
```

[↑ Back to docs](select_c_docs.md)

### `execution`

```
 * in Curl_socket_check() and Curl_poll() when no file descriptor
 * is provided to wait on, just being used to delay execution.
 * WinSock select() a...
```

[↑ Back to docs](select_c_docs.md)

### `exist`

```
/*
 * This is a wrapper around poll(). If poll() does not exist, then
 * select() is used instead. An error is returned if select() is
```

[↑ Back to docs](select_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](select_c_docs.md)


## F

### `FALSE`

```
      if(ufds[i].fd != CURL_SOCKET_BAD) {
        fds_none = FALSE;
        break;
```

[↑ Back to docs](select_c_docs.md)

### `FD_ISSET`

```
      continue;
    if(FD_ISSET(ufds[i].fd, &fds_read)) {
      if(ufds[i].events & POLLRDNORM)
```

[↑ Back to docs](select_c_docs.md)

### `FD_SET`

```
 * Return values:
 *   -1 = system call error or fd >= FD_SETSIZE
 *    0 = timeout
```

[↑ Back to docs](select_c_docs.md)

### `FD_SETSIZE`

```
 * Return values:
 *   -1 = system call error or fd >= FD_SETSIZE
 *    0 = timeout
```

[↑ Back to docs](select_c_docs.md)

### `FD_ZERO`

```

  FD_ZERO(&fds_read);
  FD_ZERO(&fds_write);
```

[↑ Back to docs](select_c_docs.md)

### `From`

```
    fd flags, or it will return WSAEINVAL. But, it also cannot be called
    with no fd_sets at all!  From the documentation:

```

[↑ Back to docs](select_c_docs.md)

### `fact`

```
 * Timeout resolution, accuracy, as well as maximum supported
 * value is system dependent, neither factor is a critical issue
 * for the intended use...
```

[↑ Back to docs](select_c_docs.md)

### `factor`

```
 * Timeout resolution, accuracy, as well as maximum supported
 * value is system dependent, neither factor is a critical issue
 * for the intended use...
```

[↑ Back to docs](select_c_docs.md)

### `fd_count`

```
  /* WinSock select() cannot handle zero events. See the comment below. */
  if((!fds_read || fds_read->fd_count == 0) &&
     (!fds_write || fds_writ...
```

[↑ Back to docs](select_c_docs.md)

### `fd_set`

```
static int our_select(curl_socket_t maxfd,   /* highest socket number */
                      fd_set *fds_read,      /* sockets ready for reading */
...
```

[↑ Back to docs](select_c_docs.md)

### `fd_sets`

```
    fd flags, or it will return WSAEINVAL. But, it also cannot be called
    with no fd_sets at all!  From the documentation:

```

[↑ Back to docs](select_c_docs.md)

### `fds_err`

```
                      fd_set *fds_write,     /* sockets ready for writing */
                      fd_set *fds_err,       /* sockets with errors */
  ...
```

[↑ Back to docs](select_c_docs.md)

### `fds_none`

```
#endif
  bool fds_none = TRUE;
  unsigned int i;
```

[↑ Back to docs](select_c_docs.md)

### `fds_read`

```
static int our_select(curl_socket_t maxfd,   /* highest socket number */
                      fd_set *fds_read,      /* sockets ready for reading */
...
```

[↑ Back to docs](select_c_docs.md)

### `fds_write`

```
                      fd_set *fds_read,      /* sockets ready for reading */
                      fd_set *fds_write,     /* sockets ready for writing...
```

[↑ Back to docs](select_c_docs.md)

### `fields`

```
 *    0 = timeout
 *    N = number of structures with non zero revent fields
 */
```

[↑ Back to docs](select_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_c_docs.md)

### `files`

```
#include "warnless.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](select_c_docs.md)

### `fine`

```
#include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#include <unistd.h>
```

[↑ Back to docs](select_c_docs.md)

### `first`

```
 *
 * CURL_CSELECT_IN - first socket is readable
 * CURL_CSELECT_IN2 - second socket is readable
```

[↑ Back to docs](select_c_docs.md)

### `flags`

```
  /* WinSock select() must not be called with an fd_set that contains zero
    fd flags, or it will return WSAEINVAL. But, it also cannot be called
  ...
```

[↑ Back to docs](select_c_docs.md)

### `fold`

```
static CURLcode cpfds_add_sock(struct curl_pollfds *cpfds,
                               curl_socket_t sock, short events, bool fold)
{
```

[↑ Back to docs](select_c_docs.md)

### `folded`

```
  }
  /* not folded, add new entry */
  if(cpfds->n >= cpfds->count) {
```

[↑ Back to docs](select_c_docs.md)

### `for`

```
/*
 * Internal function used for waiting a specific amount of ms
 * in Curl_socket_check() and Curl_poll() when no file descriptor
```

[↑ Back to docs](select_c_docs.md)

### `free`

```
  if(cpfds->allocated_pfds) {
    free(cpfds->pfds);
  }
```

[↑ Back to docs](select_c_docs.md)

### `from`

```
    if((r == -1) && (SOCKERRNO == EINTR))
      /* make EINTR from select or poll not a "lethal" error */
      r = 0;
```

[↑ Back to docs](select_c_docs.md)

### `function`

```
/*
 * Internal function used for waiting a specific amount of ms
 * in Curl_socket_check() and Curl_poll() when no file descriptor
```

[↑ Back to docs](select_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](select_c_docs.md)


## G

### `given`

```
 * A negative timeout value makes this function wait indefinitely,
 * unless no valid file descriptor is given, when this happens the
 * negative time...
```

[↑ Back to docs](select_c_docs.md)


## H

### `HAVE_POLL_FINE`

```

#if !defined(HAVE_SELECT) && !defined(HAVE_POLL_FINE)
#error "We cannot compile without select() or poll() support."
```

[↑ Back to docs](select_c_docs.md)

### `HAVE_SELECT`

```

#if !defined(HAVE_SELECT) && !defined(HAVE_POLL_FINE)
#error "We cannot compile without select() or poll() support."
```

[↑ Back to docs](select_c_docs.md)

### `HAVE_SYS_SELECT_H`

```

#ifdef HAVE_SYS_SELECT_H
#include <sys/select.h>
```

[↑ Back to docs](select_c_docs.md)

### `HAVE_UNISTD_H`

```
#include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#include <unistd.h>
```

[↑ Back to docs](select_c_docs.md)

### `handle`

```
#ifdef USE_WINSOCK
  /* WinSock select() cannot handle zero events. See the comment below. */
  if((!fds_read || fds_read->fd_count == 0) &&
```

[↑ Back to docs](select_c_docs.md)

### `happens`

```
 * A negative timeout value makes this function wait indefinitely,
 * unless no valid file descriptor is given, when this happens the
 * negative time...
```

[↑ Back to docs](select_c_docs.md)

### `has`

```
 *   -1 = system call error, or invalid timeout value
 *    0 = specified timeout has elapsed, or interrupted
 */
```

[↑ Back to docs](select_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](select_c_docs.md)

### `highest`

```
 */
static int our_select(curl_socket_t maxfd,   /* highest socket number */
                      fd_set *fds_read,      /* sockets ready for reading...
```

[↑ Back to docs](select_c_docs.md)

### `how`

```
    It is unclear why WinSock does not just handle this for us instead of
    calling this an error. Luckily, with WinSock, we can _also_ ask how
    ...
```

[↑ Back to docs](select_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](select_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](select_c_docs.md)


## I

### `INFINITE`

```
    timeout_ms = ULONG_MAX-1;
    /* do not use ULONG_MAX, because that is equal to INFINITE */
#endif
```

[↑ Back to docs](select_c_docs.md)

### `INT_MAX`

```
  /* prevent overflow, timeout_ms is typecast to int. */
#if TIMEDIFF_T_MAX > INT_MAX
  if(timeout_ms > INT_MAX)
```

[↑ Back to docs](select_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](select_c_docs.md)

### `Internal`

```
/*
 * Internal function used for waiting a specific amount of ms
 * in Curl_socket_check() and Curl_poll() when no file descriptor
```

[↑ Back to docs](select_c_docs.md)

### `ifdef`

```

#ifdef HAVE_SYS_SELECT_H
#include <sys/select.h>
```

[↑ Back to docs](select_c_docs.md)

### `ifndef`

```

#ifndef HAVE_POLL_FINE
/*
```

[↑ Back to docs](select_c_docs.md)

### `ignored`

```
 * unless no valid file descriptor is given, when this happens the
 * negative timeout is ignored and the function times out immediately.
 *
```

[↑ Back to docs](select_c_docs.md)

### `ignores`

```
  /*
     Note also that WinSock ignores the first argument, so we do not worry
     about the fact that maxfd is computed incorrectly with WinSock (s...
```

[↑ Back to docs](select_c_docs.md)

### `immediately`

```
 * Waiting indefinitely with this function is not allowed, a
 * zero or negative timeout value will return immediately.
 * Timeout resolution, accurac...
```

[↑ Back to docs](select_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](select_c_docs.md)

### `in`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_c_docs.md)

### `inc`

```

#include "curl_setup.h"

```

[↑ Back to docs](select_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](select_c_docs.md)

### `incorrectly`

```
     Note also that WinSock ignores the first argument, so we do not worry
     about the fact that maxfd is computed incorrectly with WinSock (since
...
```

[↑ Back to docs](select_c_docs.md)

### `indefinitely`

```
 * socket descriptor in a not null file descriptor set to work.
 * Waiting indefinitely with this function is not allowed, a
 * zero or negative timeo...
```

[↑ Back to docs](select_c_docs.md)

### `indicating`

```
     when function is called with a zero timeout or a negative timeout
     value indicating a blocking call should be performed. */

```

[↑ Back to docs](select_c_docs.md)

### `initial`

```

  /* Avoid initial timestamp, avoid Curl_now() call, when elapsed
     time in this function does not need to be measured. This happens
```

[↑ Back to docs](select_c_docs.md)

### `instead`

```

    It is unclear why WinSock does not just handle this for us instead of
    calling this an error. Luckily, with WinSock, we can _also_ ask how
```

[↑ Back to docs](select_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](select_c_docs.md)

### `intended`

```
 * value is system dependent, neither factor is a critical issue
 * for the intended use of this function in the library.
 *
```

[↑ Back to docs](select_c_docs.md)

### `interrupted`

```
 *   -1 = system call error, or invalid timeout value
 *    0 = specified timeout has elapsed, or interrupted
 */
```

[↑ Back to docs](select_c_docs.md)

### `invalid`

```
 * Return values:
 *   -1 = system call error, or invalid timeout value
 *    0 = specified timeout has elapsed, or interrupted
```

[↑ Back to docs](select_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_c_docs.md)

### `issue`

```
 * Timeout resolution, accuracy, as well as maximum supported
 * value is system dependent, neither factor is a critical issue
 * for the intended use...
```

[↑ Back to docs](select_c_docs.md)


## J

### `just`

```
 * in Curl_socket_check() and Curl_poll() when no file descriptor
 * is provided to wait on, just being used to delay execution.
 * WinSock select() a...
```

[↑ Back to docs](select_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](select_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](select_c_docs.md)

### `Luckily`

```
    It is unclear why WinSock does not just handle this for us instead of
    calling this an error. Luckily, with WinSock, we can _also_ ask how
    ...
```

[↑ Back to docs](select_c_docs.md)

### `large`

```
 * otherwise select() is used. An error is returned if select() is being used
 * and a file descriptor is too large for FD_SETSIZE.
 *
```

[↑ Back to docs](select_c_docs.md)

### `largest`

```
     about the fact that maxfd is computed incorrectly with WinSock (since
     curl_socket_t is unsigned in such cases and thus -1 is the largest
   ...
```

[↑ Back to docs](select_c_docs.md)

### `last`

```
#include "warnless.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](select_c_docs.md)

### `least`

```
    Any two of the parameters, readfds, writefds, or exceptfds, can be
    given as null. At least one must be non-null, and any non-null
    descript...
```

[↑ Back to docs](select_c_docs.md)

### `let`

```
    if((r == -1) && (SOCKERRNO == EINTR))
      /* make EINTR from select or poll not a "lethal" error */
      r = 0;
```

[↑ Back to docs](select_c_docs.md)

### `lethal`

```
    if((r == -1) && (SOCKERRNO == EINTR))
      /* make EINTR from select or poll not a "lethal" error */
      r = 0;
```

[↑ Back to docs](select_c_docs.md)

### `library`

```
 * value is system dependent, neither factor is a critical issue
 * for the intended use of this function in the library.
 *
```

[↑ Back to docs](select_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_c_docs.md)

### `limits`

```

#include <limits.h>

```

[↑ Back to docs](select_c_docs.md)


## M

### `MSDOS`

```

#ifdef MSDOS
#include <dos.h>  /* delay() */
```

[↑ Back to docs](select_c_docs.md)

### `make`

```
    if((r == -1) && (SOCKERRNO == EINTR))
      /* make EINTR from select or poll not a "lethal" error */
      r = 0;
```

[↑ Back to docs](select_c_docs.md)

### `makes`

```
 * This is a wrapper around select() to aid in Windows compatibility.
 * A negative timeout value makes this function wait indefinitely,
 * unless no ...
```

[↑ Back to docs](select_c_docs.md)

### `many`

```
    calling this an error. Luckily, with WinSock, we can _also_ ask how
    many bits are set on an fd_set. So, let's just check it beforehand.
  */
```

[↑ Back to docs](select_c_docs.md)

### `maxfd`

```
 */
static int our_select(curl_socket_t maxfd,   /* highest socket number */
                      fd_set *fds_read,      /* sockets ready for reading...
```

[↑ Back to docs](select_c_docs.md)

### `maximum`

```
 * zero or negative timeout value will return immediately.
 * Timeout resolution, accuracy, as well as maximum supported
 * value is system dependent,...
```

[↑ Back to docs](select_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_c_docs.md)

### `measured`

```
  /* Avoid initial timestamp, avoid Curl_now() call, when elapsed
     time in this function does not need to be measured. This happens
     when func...
```

[↑ Back to docs](select_c_docs.md)

### `mechanisms`

```
 * is provided to wait on, just being used to delay execution.
 * WinSock select() and poll() timeout mechanisms need a valid
 * socket descriptor in ...
```

[↑ Back to docs](select_c_docs.md)

### `memcpy`

```

  memcpy(new_fds, cpfds->pfds, cpfds->count * sizeof(struct pollfd));
  if(cpfds->allocated_pfds)
```

[↑ Back to docs](select_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](select_c_docs.md)

### `memset`

```
  DEBUGASSERT(cpfds);
  memset(cpfds, 0, sizeof(*cpfds));
  if(static_pfds && static_count) {
```

[↑ Back to docs](select_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_c_docs.md)

### `milliseconds`

```
                      fd_set *fds_err,       /* sockets with errors */
                      timediff_t timeout_ms) /* milliseconds to wait */
{
```

[↑ Back to docs](select_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_c_docs.md)

### `must`

```
#ifdef USE_WINSOCK
  /* WinSock select() must not be called with an fd_set that contains zero
    fd flags, or it will return WSAEINVAL. But, it also ...
```

[↑ Back to docs](select_c_docs.md)


## N

### `NULL`

```
#endif
  r = poll(NULL, 0, (int)timeout_ms);
#else
```

[↑ Back to docs](select_c_docs.md)

### `Note`

```
  /*
     Note also that WinSock ignores the first argument, so we do not worry
     about the fact that maxfd is computed incorrectly with WinSock (s...
```

[↑ Back to docs](select_c_docs.md)

### `need`

```
 * is provided to wait on, just being used to delay execution.
 * WinSock select() and poll() timeout mechanisms need a valid
 * socket descriptor in ...
```

[↑ Back to docs](select_c_docs.md)

### `negative`

```
 * Waiting indefinitely with this function is not allowed, a
 * zero or negative timeout value will return immediately.
 * Timeout resolution, accurac...
```

[↑ Back to docs](select_c_docs.md)

### `neither`

```
 * Timeout resolution, accuracy, as well as maximum supported
 * value is system dependent, neither factor is a critical issue
 * for the intended use...
```

[↑ Back to docs](select_c_docs.md)

### `new`

```
{
  struct pollfd *new_fds;
  unsigned int new_count = cpfds->count + inc;
```

[↑ Back to docs](select_c_docs.md)

### `new_count`

```
  struct pollfd *new_fds;
  unsigned int new_count = cpfds->count + inc;

```

[↑ Back to docs](select_c_docs.md)

### `new_fds`

```
{
  struct pollfd *new_fds;
  unsigned int new_count = cpfds->count + inc;
```

[↑ Back to docs](select_c_docs.md)

### `nfds`

```
 */
int Curl_poll(struct pollfd ufds[], unsigned int nfds, timediff_t timeout_ms)
{
```

[↑ Back to docs](select_c_docs.md)

### `non`

```
    Any two of the parameters, readfds, writefds, or exceptfds, can be
    given as null. At least one must be non-null, and any non-null
    descript...
```

[↑ Back to docs](select_c_docs.md)

### `not`

```
#if !defined(HAVE_SELECT) && !defined(HAVE_POLL_FINE)
#error "We cannot compile without select() or poll() support."
#endif
```

[↑ Back to docs](select_c_docs.md)

### `null`

```
 * WinSock select() and poll() timeout mechanisms need a valid
 * socket descriptor in a not null file descriptor set to work.
 * Waiting indefinitely...
```

[↑ Back to docs](select_c_docs.md)

### `num`

```
 *    0 = timeout
 *    N = number of signalled file descriptors
 */
```

[↑ Back to docs](select_c_docs.md)

### `number`

```
 *    0 = timeout
 *    N = number of signalled file descriptors
 */
```

[↑ Back to docs](select_c_docs.md)


## O

### `occurred`

```
 * CURL_CSELECT_OUT - write socket is writable
 * CURL_CSELECT_ERR - an error condition occurred
 */
```

[↑ Back to docs](select_c_docs.md)

### `one`

```
    Any two of the parameters, readfds, writefds, or exceptfds, can be
    given as null. At least one must be non-null, and any non-null
    descript...
```

[↑ Back to docs](select_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_c_docs.md)

### `order`

```
#include "warnless.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](select_c_docs.md)

### `otherwise`

```
 * when a fine poll() is available, in order to avoid limits with FD_SETSIZE,
 * otherwise select() is used. An error is returned if select() is being...
```

[↑ Back to docs](select_c_docs.md)

### `our_select`

```
 */
static int our_select(curl_socket_t maxfd,   /* highest socket number */
                      fd_set *fds_read,      /* sockets ready for reading...
```

[↑ Back to docs](select_c_docs.md)

### `out`

```
#if !defined(HAVE_SELECT) && !defined(HAVE_POLL_FINE)
#error "We cannot compile without select() or poll() support."
#endif
```

[↑ Back to docs](select_c_docs.md)

### `overflow`

```
#elif defined(_WIN32)
  /* prevent overflow, timeout_ms is typecast to ULONG/DWORD. */
#if TIMEDIFF_T_MAX >= ULONG_MAX
```

[↑ Back to docs](select_c_docs.md)


## P

### `POLLERR`

```
  if(readfd0 != CURL_SOCKET_BAD) {
    if(pfd[num].revents & (POLLRDNORM|POLLIN|POLLERR|POLLHUP))
      r |= CURL_CSELECT_IN;
```

[↑ Back to docs](select_c_docs.md)

### `POLLHUP`

```
  if(readfd0 != CURL_SOCKET_BAD) {
    if(pfd[num].revents & (POLLRDNORM|POLLIN|POLLERR|POLLHUP))
      r |= CURL_CSELECT_IN;
```

[↑ Back to docs](select_c_docs.md)

### `POLLIN`

```
    pfd[num].fd = readfd0;
    pfd[num].events = POLLRDNORM|POLLIN|POLLRDBAND|POLLPRI;
    pfd[num].revents = 0;
```

[↑ Back to docs](select_c_docs.md)

### `POLLNVAL`

```
      r |= CURL_CSELECT_IN;
    if(pfd[num].revents & (POLLPRI|POLLNVAL))
      r |= CURL_CSELECT_ERR;
```

[↑ Back to docs](select_c_docs.md)

### `POLLOUT`

```
    pfd[num].fd = writefd;
    pfd[num].events = POLLWRNORM|POLLOUT|POLLPRI;
    pfd[num].revents = 0;
```

[↑ Back to docs](select_c_docs.md)

### `POLLPRI`

```
    pfd[num].fd = readfd0;
    pfd[num].events = POLLRDNORM|POLLIN|POLLRDBAND|POLLPRI;
    pfd[num].revents = 0;
```

[↑ Back to docs](select_c_docs.md)

### `POLLRDBAND`

```
    pfd[num].fd = readfd0;
    pfd[num].events = POLLRDNORM|POLLIN|POLLRDBAND|POLLPRI;
    pfd[num].revents = 0;
```

[↑ Back to docs](select_c_docs.md)

### `POLLRDNORM`

```
    pfd[num].fd = readfd0;
    pfd[num].events = POLLRDNORM|POLLIN|POLLRDBAND|POLLPRI;
    pfd[num].revents = 0;
```

[↑ Back to docs](select_c_docs.md)

### `POLLWRNORM`

```
    pfd[num].fd = writefd;
    pfd[num].events = POLLWRNORM|POLLOUT|POLLPRI;
    pfd[num].revents = 0;
```

[↑ Back to docs](select_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](select_c_docs.md)

### `parameters`

```

    Any two of the parameters, readfds, writefds, or exceptfds, can be
    given as null. At least one must be non-null, and any non-null
```

[↑ Back to docs](select_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_c_docs.md)

### `pending_ms`

```
#ifdef HAVE_POLL_FINE
  int pending_ms;
#else
```

[↑ Back to docs](select_c_docs.md)

### `pending_tv`

```
  {
    struct timeval pending_tv;
    r = select(0, NULL, NULL, NULL, curlx_mstotv(&pending_tv, timeout_ms));
```

[↑ Back to docs](select_c_docs.md)

### `performed`

```
     when function is called with a zero timeout or a negative timeout
     value indicating a blocking call should be performed. */

```

[↑ Back to docs](select_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](select_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](select_c_docs.md)

### `pfd`

```
{
  struct pollfd pfd[3];
  int num;
```

[↑ Back to docs](select_c_docs.md)

### `pfds`

```

void Curl_pollfds_init(struct curl_pollfds *cpfds,
                       struct pollfd *static_pfds,
```

[↑ Back to docs](select_c_docs.md)

### `poll`

```
#if !defined(HAVE_SELECT) && !defined(HAVE_POLL_FINE)
#error "We cannot compile without select() or poll() support."
#endif
```

[↑ Back to docs](select_c_docs.md)

### `pollfd`

```
{
  struct pollfd pfd[3];
  int num;
```

[↑ Back to docs](select_c_docs.md)

### `prevent`

```
#elif defined(_WIN32)
  /* prevent overflow, timeout_ms is typecast to ULONG/DWORD. */
#if TIMEDIFF_T_MAX >= ULONG_MAX
```

[↑ Back to docs](select_c_docs.md)

### `provided`

```
 * in Curl_socket_check() and Curl_poll() when no file descriptor
 * is provided to wait on, just being used to delay execution.
 * WinSock select() a...
```

[↑ Back to docs](select_c_docs.md)

### `ptimeout`

```
  struct timeval pending_tv;
  struct timeval *ptimeout;

```

[↑ Back to docs](select_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_c_docs.md)


## R

### `Return`

```
 *
 * Return values:
 *   -1 = system call error, or invalid timeout value
```

[↑ Back to docs](select_c_docs.md)

### `read`

```
static int our_select(curl_socket_t maxfd,   /* highest socket number */
                      fd_set *fds_read,      /* sockets ready for reading */
...
```

[↑ Back to docs](select_c_docs.md)

### `readable`

```
 *
 * CURL_CSELECT_IN - first socket is readable
 * CURL_CSELECT_IN2 - second socket is readable
```

[↑ Back to docs](select_c_docs.md)

### `readfd0`

```
 */
int Curl_socket_check(curl_socket_t readfd0, /* two sockets to read from */
                      curl_socket_t readfd1,
```

[↑ Back to docs](select_c_docs.md)

### `readfd1`

```
int Curl_socket_check(curl_socket_t readfd0, /* two sockets to read from */
                      curl_socket_t readfd1,
                      curl_so...
```

[↑ Back to docs](select_c_docs.md)

### `readfds`

```

    Any two of the parameters, readfds, writefds, or exceptfds, can be
    given as null. At least one must be non-null, and any non-null
```

[↑ Back to docs](select_c_docs.md)

### `reading`

```
static int our_select(curl_socket_t maxfd,   /* highest socket number */
                      fd_set *fds_read,      /* sockets ready for reading */
...
```

[↑ Back to docs](select_c_docs.md)

### `ready`

```
static int our_select(curl_socket_t maxfd,   /* highest socket number */
                      fd_set *fds_read,      /* sockets ready for reading */
...
```

[↑ Back to docs](select_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_c_docs.md)

### `resolution`

```
 * zero or negative timeout value will return immediately.
 * Timeout resolution, accuracy, as well as maximum supported
 * value is system dependent,...
```

[↑ Back to docs](select_c_docs.md)

### `return`

```
 * Waiting indefinitely with this function is not allowed, a
 * zero or negative timeout value will return immediately.
 * Timeout resolution, accurac...
```

[↑ Back to docs](select_c_docs.md)

### `returned`

```
 * when a fine poll() is available, in order to avoid limits with FD_SETSIZE,
 * otherwise select() is used. An error is returned if select() is being...
```

[↑ Back to docs](select_c_docs.md)

### `revent`

```
#elif defined(_WIN32)
  /* prevent overflow, timeout_ms is typecast to ULONG/DWORD. */
#if TIMEDIFF_T_MAX >= ULONG_MAX
```

[↑ Back to docs](select_c_docs.md)

### `revents`

```
    pfd[num].events = POLLRDNORM|POLLIN|POLLRDBAND|POLLPRI;
    pfd[num].revents = 0;
    num++;
```

[↑ Back to docs](select_c_docs.md)


## S

### `SET_SOCKERRNO`

```
  if(timeout_ms < 0) {
    SET_SOCKERRNO(EINVAL);
    return -1;
```

[↑ Back to docs](select_c_docs.md)

### `SOCKERRNO`

```
  if(timeout_ms < 0) {
    SET_SOCKERRNO(EINVAL);
    return -1;
```

[↑ Back to docs](select_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](select_c_docs.md)

### `See`

```
#ifdef USE_WINSOCK
  /* WinSock select() cannot handle zero events. See the comment below. */
  if((!fds_read || fds_read->fd_count == 0) &&
```

[↑ Back to docs](select_c_docs.md)

### `Sleep`

```
#endif
  Sleep((ULONG)timeout_ms);
#else
```

[↑ Back to docs](select_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](select_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](select_c_docs.md)

### `second`

```
                      fd_set *fds_err,       /* sockets with errors */
                      timediff_t timeout_ms) /* milliseconds to wait */
{
```

[↑ Back to docs](select_c_docs.md)

### `select`

```
#ifdef HAVE_SYS_SELECT_H
#include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
```

[↑ Back to docs](select_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](select_c_docs.md)

### `short`

```
static CURLcode cpfds_add_sock(struct curl_pollfds *cpfds,
                               curl_socket_t sock, short events, bool fold)
{
```

[↑ Back to docs](select_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_c_docs.md)

### `signalled`

```
 *    0 = timeout
 *    N = number of signalled file descriptors
 */
```

[↑ Back to docs](select_c_docs.md)

### `since`

```
     Note also that WinSock ignores the first argument, so we do not worry
     about the fact that maxfd is computed incorrectly with WinSock (since
...
```

[↑ Back to docs](select_c_docs.md)

### `size_t`

```
{
  size_t i;

```

[↑ Back to docs](select_c_docs.md)

### `sizeof`

```
  DEBUGASSERT(cpfds);
  memset(cpfds, 0, sizeof(*cpfds));
  if(static_pfds && static_count) {
```

[↑ Back to docs](select_c_docs.md)

### `sock`

```
 * Internal function used for waiting a specific amount of ms
 * in Curl_socket_check() and Curl_poll() when no file descriptor
 * is provided to wait...
```

[↑ Back to docs](select_c_docs.md)

### `socket`

```
 * Internal function used for waiting a specific amount of ms
 * in Curl_socket_check() and Curl_poll() when no file descriptor
 * is provided to wait...
```

[↑ Back to docs](select_c_docs.md)

### `sockets`

```
static int our_select(curl_socket_t maxfd,   /* highest socket number */
                      fd_set *fds_read,      /* sockets ready for reading */
...
```

[↑ Back to docs](select_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_c_docs.md)

### `specific`

```
/*
 * Internal function used for waiting a specific amount of ms
 * in Curl_socket_check() and Curl_poll() when no file descriptor
```

[↑ Back to docs](select_c_docs.md)

### `specified`

```
 *   -1 = system call error, or invalid timeout value
 *    0 = specified timeout has elapsed, or interrupted
 */
```

[↑ Back to docs](select_c_docs.md)

### `static`

```
 */
static int our_select(curl_socket_t maxfd,   /* highest socket number */
                      fd_set *fds_read,      /* sockets ready for reading...
```

[↑ Back to docs](select_c_docs.md)

### `static_count`

```
                       struct pollfd *static_pfds,
                       unsigned int static_count)
{
```

[↑ Back to docs](select_c_docs.md)

### `static_pfds`

```
void Curl_pollfds_init(struct curl_pollfds *cpfds,
                       struct pollfd *static_pfds,
                       unsigned int static_count...
```

[↑ Back to docs](select_c_docs.md)

### `static_wfds`

```
void Curl_waitfds_init(struct curl_waitfds *cwfds,
                       struct curl_waitfd *static_wfds,
                       unsigned int static_...
```

[↑ Back to docs](select_c_docs.md)

### `struct`

```
  {
    struct timeval pending_tv;
    r = select(0, NULL, NULL, NULL, curlx_mstotv(&pending_tv, timeout_ms));
```

[↑ Back to docs](select_c_docs.md)

### `structures`

```
 *    0 = timeout
 *    N = number of structures with non zero revent fields
 */
```

[↑ Back to docs](select_c_docs.md)

### `such`

```
     about the fact that maxfd is computed incorrectly with WinSock (since
     curl_socket_t is unsigned in such cases and thus -1 is the largest
   ...
```

[↑ Back to docs](select_c_docs.md)

### `support`

```
#if !defined(HAVE_SELECT) && !defined(HAVE_POLL_FINE)
#error "We cannot compile without select() or poll() support."
#endif
```

[↑ Back to docs](select_c_docs.md)

### `supported`

```
 * zero or negative timeout value will return immediately.
 * Timeout resolution, accuracy, as well as maximum supported
 * value is system dependent,...
```

[↑ Back to docs](select_c_docs.md)

### `sys`

```
#ifdef HAVE_SYS_SELECT_H
#include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
```

[↑ Back to docs](select_c_docs.md)

### `system`

```
 * Timeout resolution, accuracy, as well as maximum supported
 * value is system dependent, neither factor is a critical issue
 * for the intended use...
```

[↑ Back to docs](select_c_docs.md)


## T

### `TIMEDIFF_T_MAX`

```
  /* prevent overflow, timeout_ms is typecast to ULONG/DWORD. */
#if TIMEDIFF_T_MAX >= ULONG_MAX
  if(timeout_ms >= ULONG_MAX)
```

[↑ Back to docs](select_c_docs.md)

### `TRUE`

```
#endif
  bool fds_none = TRUE;
  unsigned int i;
```

[↑ Back to docs](select_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_c_docs.md)

### `Timeout`

```
 * zero or negative timeout value will return immediately.
 * Timeout resolution, accuracy, as well as maximum supported
 * value is system dependent,...
```

[↑ Back to docs](select_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_c_docs.md)

### `that`

```
    timeout_ms = ULONG_MAX-1;
    /* do not use ULONG_MAX, because that is equal to INFINITE */
#endif
```

[↑ Back to docs](select_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_c_docs.md)

### `then`

```
/*
 * This is a wrapper around poll(). If poll() does not exist, then
 * select() is used instead. An error is returned if select() is
```

[↑ Back to docs](select_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_c_docs.md)

### `thus`

```
     about the fact that maxfd is computed incorrectly with WinSock (since
     curl_socket_t is unsigned in such cases and thus -1 is the largest
   ...
```

[↑ Back to docs](select_c_docs.md)

### `time`

```
#include "select.h"
#include "timediff.h"
#include "warnless.h"
```

[↑ Back to docs](select_c_docs.md)

### `timediff`

```
#include "select.h"
#include "timediff.h"
#include "warnless.h"
```

[↑ Back to docs](select_c_docs.md)

### `timediff_t`

```
 */
int Curl_wait_ms(timediff_t timeout_ms)
{
```

[↑ Back to docs](select_c_docs.md)

### `timeout`

```
 * is provided to wait on, just being used to delay execution.
 * WinSock select() and poll() timeout mechanisms need a valid
 * socket descriptor in ...
```

[↑ Back to docs](select_c_docs.md)

### `timeout_ms`

```
 */
int Curl_wait_ms(timediff_t timeout_ms)
{
```

[↑ Back to docs](select_c_docs.md)

### `times`

```
 * unless no valid file descriptor is given, when this happens the
 * negative timeout is ignored and the function times out immediately.
 *
```

[↑ Back to docs](select_c_docs.md)

### `timestamp`

```

  /* Avoid initial timestamp, avoid Curl_now() call, when elapsed
     time in this function does not need to be measured. This happens
```

[↑ Back to docs](select_c_docs.md)

### `timeval`

```
  {
    struct timeval pending_tv;
    r = select(0, NULL, NULL, NULL, curlx_mstotv(&pending_tv, timeout_ms));
```

[↑ Back to docs](select_c_docs.md)

### `too`

```
 * otherwise select() is used. An error is returned if select() is being used
 * and a file descriptor is too large for FD_SETSIZE.
 *
```

[↑ Back to docs](select_c_docs.md)

### `two`

```

    Any two of the parameters, readfds, writefds, or exceptfds, can be
    given as null. At least one must be non-null, and any non-null
```

[↑ Back to docs](select_c_docs.md)

### `typecast`

```
#elif defined(_WIN32)
  /* prevent overflow, timeout_ms is typecast to ULONG/DWORD. */
#if TIMEDIFF_T_MAX >= ULONG_MAX
```

[↑ Back to docs](select_c_docs.md)


## U

### `ULONG`

```
#elif defined(_WIN32)
  /* prevent overflow, timeout_ms is typecast to ULONG/DWORD. */
#if TIMEDIFF_T_MAX >= ULONG_MAX
```

[↑ Back to docs](select_c_docs.md)

### `ULONG_MAX`

```
  /* prevent overflow, timeout_ms is typecast to ULONG/DWORD. */
#if TIMEDIFF_T_MAX >= ULONG_MAX
  if(timeout_ms >= ULONG_MAX)
```

[↑ Back to docs](select_c_docs.md)

### `USE_WINSOCK`

```
#endif /* HAVE_POLL_FINE */
#endif /* USE_WINSOCK */
  if(r) {
```

[↑ Back to docs](select_c_docs.md)

### `ufds`

```
 */
int Curl_poll(struct pollfd ufds[], unsigned int nfds, timediff_t timeout_ms)
{
```

[↑ Back to docs](select_c_docs.md)

### `unclear`

```

    It is unclear why WinSock does not just handle this for us instead of
    calling this an error. Luckily, with WinSock, we can _also_ ask how
```

[↑ Back to docs](select_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](select_c_docs.md)

### `unistd`

```
#elif defined(HAVE_UNISTD_H)
#include <unistd.h>
#endif
```

[↑ Back to docs](select_c_docs.md)

### `unless`

```
 * A negative timeout value makes this function wait indefinitely,
 * unless no valid file descriptor is given, when this happens the
 * negative time...
```

[↑ Back to docs](select_c_docs.md)

### `unsigned`

```

  r = Curl_poll(pfd, (unsigned int)num, timeout_ms);
  if(r <= 0)
```

[↑ Back to docs](select_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "connect.h"
```

[↑ Back to docs](select_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_c_docs.md)

### `used`

```
/*
 * Internal function used for waiting a specific amount of ms
 * in Curl_socket_check() and Curl_poll() when no file descriptor
```

[↑ Back to docs](select_c_docs.md)

### `uses`

```
/*
 * Wait for read or write events on a set of file descriptors. It uses poll()
 * when a fine poll() is available, in order to avoid limits with FD_...
```

[↑ Back to docs](select_c_docs.md)


## V

### `VERIFY_SOCK`

```
      continue;
    VERIFY_SOCK(ufds[i].fd);
    if(ufds[i].events & (POLLIN|POLLOUT|POLLPRI|
```

[↑ Back to docs](select_c_docs.md)

### `valid`

```
 * is provided to wait on, just being used to delay execution.
 * WinSock select() and poll() timeout mechanisms need a valid
 * socket descriptor in ...
```

[↑ Back to docs](select_c_docs.md)

### `value`

```
 * Waiting indefinitely with this function is not allowed, a
 * zero or negative timeout value will return immediately.
 * Timeout resolution, accurac...
```

[↑ Back to docs](select_c_docs.md)

### `values`

```
 *
 * Return values:
 *   -1 = system call error, or invalid timeout value
```

[↑ Back to docs](select_c_docs.md)

### `void`

```
 * Wait for read or write events on a set of file descriptors. It uses poll()
 * when a fine poll() is available, in order to avoid limits with FD_SET...
```

[↑ Back to docs](select_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](select_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](select_c_docs.md)

### `WSAEINVAL`

```
  /* WinSock select() must not be called with an fd_set that contains zero
    fd flags, or it will return WSAEINVAL. But, it also cannot be called
  ...
```

[↑ Back to docs](select_c_docs.md)

### `Wait`

```
 * socket descriptor in a not null file descriptor set to work.
 * Waiting indefinitely with this function is not allowed, a
 * zero or negative timeo...
```

[↑ Back to docs](select_c_docs.md)

### `Waiting`

```
 * socket descriptor in a not null file descriptor set to work.
 * Waiting indefinitely with this function is not allowed, a
 * zero or negative timeo...
```

[↑ Back to docs](select_c_docs.md)

### `WinSock`

```
 * is provided to wait on, just being used to delay execution.
 * WinSock select() and poll() timeout mechanisms need a valid
 * socket descriptor in ...
```

[↑ Back to docs](select_c_docs.md)

### `Windows`

```
/*
 * This is a wrapper around select() to aid in Windows compatibility.
 * A negative timeout value makes this function wait indefinitely,
```

[↑ Back to docs](select_c_docs.md)

### `wait`

```
/*
 * Internal function used for waiting a specific amount of ms
 * in Curl_socket_check() and Curl_poll() when no file descriptor
```

[↑ Back to docs](select_c_docs.md)

### `waiting`

```
/*
 * Internal function used for waiting a specific amount of ms
 * in Curl_socket_check() and Curl_poll() when no file descriptor
```

[↑ Back to docs](select_c_docs.md)

### `warnless`

```
#include "timediff.h"
#include "warnless.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](select_c_docs.md)

### `well`

```
 * zero or negative timeout value will return immediately.
 * Timeout resolution, accuracy, as well as maximum supported
 * value is system dependent,...
```

[↑ Back to docs](select_c_docs.md)

### `wfds`

```

void Curl_waitfds_init(struct curl_waitfds *cwfds,
                       struct curl_waitfd *static_wfds,
```

[↑ Back to docs](select_c_docs.md)

### `when`

```
 * Internal function used for waiting a specific amount of ms
 * in Curl_socket_check() and Curl_poll() when no file descriptor
 * is provided to wait...
```

[↑ Back to docs](select_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](select_c_docs.md)

### `why`

```

    It is unclear why WinSock does not just handle this for us instead of
    calling this an error. Luckily, with WinSock, we can _also_ ask how
```

[↑ Back to docs](select_c_docs.md)

### `will`

```
 * Waiting indefinitely with this function is not allowed, a
 * zero or negative timeout value will return immediately.
 * Timeout resolution, accurac...
```

[↑ Back to docs](select_c_docs.md)

### `with`

```
#if !defined(HAVE_SELECT) && !defined(HAVE_POLL_FINE)
#error "We cannot compile without select() or poll() support."
#endif
```

[↑ Back to docs](select_c_docs.md)

### `without`

```
#if !defined(HAVE_SELECT) && !defined(HAVE_POLL_FINE)
#error "We cannot compile without select() or poll() support."
#endif
```

[↑ Back to docs](select_c_docs.md)

### `work`

```
 * WinSock select() and poll() timeout mechanisms need a valid
 * socket descriptor in a not null file descriptor set to work.
 * Waiting indefinitely...
```

[↑ Back to docs](select_c_docs.md)

### `worry`

```
  /*
     Note also that WinSock ignores the first argument, so we do not worry
     about the fact that maxfd is computed incorrectly with WinSock (s...
```

[↑ Back to docs](select_c_docs.md)

### `wrapper`

```
/*
 * This is a wrapper around select() to aid in Windows compatibility.
 * A negative timeout value makes this function wait indefinitely,
```

[↑ Back to docs](select_c_docs.md)

### `writable`

```
 * CURL_CSELECT_IN2 - second socket is readable
 * CURL_CSELECT_OUT - write socket is writable
 * CURL_CSELECT_ERR - an error condition occurred
```

[↑ Back to docs](select_c_docs.md)

### `write`

```
                      fd_set *fds_read,      /* sockets ready for reading */
                      fd_set *fds_write,     /* sockets ready for writing...
```

[↑ Back to docs](select_c_docs.md)

### `writefd`

```

    Any two of the parameters, readfds, writefds, or exceptfds, can be
    given as null. At least one must be non-null, and any non-null
```

[↑ Back to docs](select_c_docs.md)

### `writefds`

```

    Any two of the parameters, readfds, writefds, or exceptfds, can be
    given as null. At least one must be non-null, and any non-null
```

[↑ Back to docs](select_c_docs.md)

### `writing`

```
                      fd_set *fds_read,      /* sockets ready for reading */
                      fd_set *fds_write,     /* sockets ready for writing...
```

[↑ Back to docs](select_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_c_docs.md)


## Z

### `zero`

```
 * Waiting indefinitely with this function is not allowed, a
 * zero or negative timeout value will return immediately.
 * Timeout resolution, accurac...
```

[↑ Back to docs](select_c_docs.md)


## _

### `_also_`

```
    It is unclear why WinSock does not just handle this for us instead of
    calling this an error. Luckily, with WinSock, we can _also_ ask how
    ...
```

[↑ Back to docs](select_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
