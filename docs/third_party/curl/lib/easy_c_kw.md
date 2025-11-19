# Keywords Index: easy.c

**Source:** `third_party/curl/lib/easy.c`
**Total Keywords:** 500

---


## A

### `ADDED`

```
        infof(easy, "socket cb: socket %" CURL_FORMAT_SOCKET_T
              " ADDED as %s%s", s,
              (what&CURL_POLL_IN)?"IN":"",
```

[↑ Back to docs](easy_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_c_docs.md)

### `API`

```
 *
 * Runs a transfer in a blocking manner using the events-based API
 */
```

[↑ Back to docs](easy_c_docs.md)

### `Action`

```
 *
 * Action is a bitmask consisting of CURLPAUSE_* bits in curl/curl.h
 *
```

[↑ Back to docs](easy_c_docs.md)

### `Already`

```
  if(initialized) {
    /* Already initialized, do not do it again, but bump the variable anyway to
       work like curl_global_init() and require th...
```

[↑ Back to docs](easy_c_docs.md)

### `about`

```
 *
 * Callback that gets called with information about socket activity to
 * monitor.
```

[↑ Back to docs](easy_c_docs.md)

### `above`

```
static int events_timer(struct Curl_multi *multi,    /* multi handle */
                        long timeout_ms, /* see above */
                     ...
```

[↑ Back to docs](easy_c_docs.md)

### `act`

```

  /* Call the actual init function, but without setting */
  result = global_init(flags, FALSE);
```

[↑ Back to docs](easy_c_docs.md)

### `action`

```
      ev->ms = 0;
      /* fprintf(stderr, "call curl_multi_socket_action(TIMEOUT)\n"); */
      mcode = curl_multi_socket_action(multi, CURL_SOCKET_T...
```

[↑ Back to docs](easy_c_docs.md)

### `activity`

```
 *
 * Callback that gets called with information about socket activity to
 * monitor.
```

[↑ Back to docs](easy_c_docs.md)

### `actual`

```

  /* Call the actual init function, but without setting */
  result = global_init(flags, FALSE);
```

[↑ Back to docs](easy_c_docs.md)

### `adds`

```
 *
 * CONCEPT: This function creates a multi handle, adds the easy handle to it,
 * runs curl_multi_perform() until the transfer is done, then detache...
```

[↑ Back to docs](easy_c_docs.md)

### `after`

```
    struct curltime before;
    struct curltime after;

```

[↑ Back to docs](easy_c_docs.md)

### `afterwards`

```
  /* Copy src->set into dst->set first, then deal with the strings
     afterwards */
  dst->set = src->set;
```

[↑ Back to docs](easy_c_docs.md)

### `again`

```
  if(memoryfuncs) {
    /* Setup the default memory functions here (again) */
    Curl_cmalloc = (curl_malloc_callback)malloc;
```

[↑ Back to docs](easy_c_docs.md)

### `alive`

```

  /* The multi handle is kept alive, owned by the easy handle */
  return result;
```

[↑ Back to docs](easy_c_docs.md)

### `all`

```
 * ways, but at this point it must be defined as the system-supplied strdup
 * so the callback pointer is initialized correctly.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `alloc`

```
 */
curl_malloc_callback Curl_cmalloc = (curl_malloc_callback)malloc;
curl_free_callback Curl_cfree = (curl_free_callback)free;
```

[↑ Back to docs](easy_c_docs.md)

### `allow`

```
{
  /* this struct is made static to allow it to be used after this function
     returns and curl_multi_remove_handle() is called */
```

[↑ Back to docs](easy_c_docs.md)

### `allowed`

```
 *
 * NOTE: This is one of few API functions that are allowed to be called from
 * within a callback.
```

[↑ Back to docs](easy_c_docs.md)

### `allows`

```
/*
 * curl_easy_getinfo() is an external interface that allows an app to retrieve
 * information from a performed transfer and similar.
```

[↑ Back to docs](easy_c_docs.md)

### `already`

```
 * If a memory-using function (like curl_getenv) is used before
 * curl_global_init() is called, we need to have these pointers set already.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_c_docs.md)

### `altsvc`

```
#include "dynbuf.h"
#include "altsvc.h"
#include "hsts.h"
```

[↑ Back to docs](easy_c_docs.md)

### `always`

```
 *
 * Returns always 0.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `amigaos`

```
#include "mime.h"
#include "amigaos.h"
#include "macos.h"
```

[↑ Back to docs](easy_c_docs.md)

### `amount`

```
    /* Already initialized, do not do it again, but bump the variable anyway to
       work like curl_global_init() and require the same amount of cle...
```

[↑ Back to docs](easy_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_c_docs.md)

### `any`

```
  if(initialized) {
    /* Already initialized, do not do it again, but bump the variable anyway to
       work like curl_global_init() and require th...
```

[↑ Back to docs](easy_c_docs.md)

### `anything`

```
 * curl_easy_init() is the external interface to alloc, setup and init an
 * easy handle that is returned. If anything goes wrong, NULL is returned.
 ...
```

[↑ Back to docs](easy_c_docs.md)

### `anyway`

```
  if(initialized) {
    /* Already initialized, do not do it again, but bump the variable anyway to
       work like curl_global_init() and require th...
```

[↑ Back to docs](easy_c_docs.md)

### `app`

```
    if(what == CURL_POLL_REMOVE) {
      /* this happens a bit too often, libcurl fix perhaps? */
      /* fprintf(stderr,
```

[↑ Back to docs](easy_c_docs.md)

### `application`

```
/*
 * curl_easy_pause() allows an application to pause or unpause a specific
 * transfer and direction. This function sets the full new state for the
```

[↑ Back to docs](easy_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_c_docs.md)

### `areas`

```

  /* duplicate memory areas pointed to */
  i = STRING_COPYPOSTFIELDS;
```

[↑ Back to docs](easy_c_docs.md)

### `arg`

```
    /* we do not really care about the "msgs_in_queue" value returned in the
       second argument */
    msg = curl_multi_info_read(multi, &pollrc);
```

[↑ Back to docs](easy_c_docs.md)

### `argument`

```
    /* we do not really care about the "msgs_in_queue" value returned in the
       second argument */
    msg = curl_multi_info_read(multi, &pollrc);
```

[↑ Back to docs](easy_c_docs.md)

### `around`

```
 * REALITY: it cannot just create and destroy the multi handle that easily. It
 * needs to keep it around since if this easy handle is used again by t...
```

[↑ Back to docs](easy_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](easy_c_docs.md)

### `array`

```

    /* populate the fds[] array */
    for(m = ev->list, f = &fds[0]; m; m = m->next) {
```

[↑ Back to docs](easy_c_docs.md)

### `asap`

```
    /* timeout is already reached! */
    timeout_ms = 1; /* trigger asap */

```

[↑ Back to docs](easy_c_docs.md)

### `asi`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_c_docs.md)

### `asked`

```
      /* fprintf(stderr,
         "%s: socket %d asked to be REMOVED but not present!\n",
                 __func__, s); */
```

[↑ Back to docs](easy_c_docs.md)

### `assign`

```

  /* assign this after curl_multi_add_handle() */
  data->multi_easy = multi;
```

[↑ Back to docs](easy_c_docs.md)

### `async`

```
  if(Curl_resolver_duphandle(outcurl,
                             &outcurl->state.async.resolver,
                             data->state.async.reso...
```

[↑ Back to docs](easy_c_docs.md)

### `atm`

```

  /* ignoring the return code is not nice, but atm we cannot really handle
     a failure here, room for future improvement! */
```

[↑ Back to docs](easy_c_docs.md)

### `attach`

```
  else {
    /* this multi handle will only ever have a single easy handled attached
       to it, so make it use minimal hashes */
```

[↑ Back to docs](easy_c_docs.md)

### `attached`

```
  else {
    /* this multi handle will only ever have a single easy handled attached
       to it, so make it use minimal hashes */
```

[↑ Back to docs](easy_c_docs.md)

### `auth`

```

  /* zero out authentication data: */
  memset(&data->state.authhost, 0, sizeof(struct auth));
```

[↑ Back to docs](easy_c_docs.md)

### `authentication`

```

  /* zero out authentication data: */
  memset(&data->state.authhost, 0, sizeof(struct auth));
```

[↑ Back to docs](easy_c_docs.md)

### `authhost`

```
  /* zero out authentication data: */
  memset(&data->state.authhost, 0, sizeof(struct auth));
  memset(&data->state.authproxy, 0, sizeof(struct auth)...
```

[↑ Back to docs](easy_c_docs.md)

### `authproxy`

```
  memset(&data->state.authhost, 0, sizeof(struct auth));
  memset(&data->state.authproxy, 0, sizeof(struct auth));

```

[↑ Back to docs](easy_c_docs.md)

### `avail`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_c_docs.md)


## B

### `BLOB_LAST`

```
  memset(dst->set.str, 0, STRING_LAST * sizeof(char *));
  memset(dst->set.blobs, 0, BLOB_LAST * sizeof(struct curl_blob *));

```

[↑ Back to docs](easy_c_docs.md)

### `backend`

```
/*
 * curl_global_sslset() globally initializes the SSL backend to use.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `based`

```
 *
 * Do the multi handle setups that only event-based transfers need.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_c_docs.md)

### `because`

```
  /* Unpausing writes is detected on the next run in
   * transfer.c:Curl_readwrite(). This is because this may result
   * in a transfer error if the...
```

[↑ Back to docs](easy_c_docs.md)

### `been`

```
  /* Reinitialize an SSL engine for the new handle
   * note: the engine name has already been copied by dupset */
  if(outcurl->set.str[STRING_SSL_EN...
```

[↑ Back to docs](easy_c_docs.md)

### `before`

```
/*
 * If a memory-using function (like curl_getenv) is used before
 * curl_global_init() is called, we need to have these pointers set already.
```

[↑ Back to docs](easy_c_docs.md)

### `being`

```
      else {
        /* The socket 's' is already being monitored, update the activity
           mask. Convert from libcurl bitmask to the poll one. ...
```

[↑ Back to docs](easy_c_docs.md)

### `bit`

```
/**
 * curl_global_init() globally initializes curl given a bitwise set of the
 * different features of what to initialize.
```

[↑ Back to docs](easy_c_docs.md)

### `bitmask`

```
        /* The socket 's' is already being monitored, update the activity
           mask. Convert from libcurl bitmask to the poll one. */
        m-...
```

[↑ Back to docs](easy_c_docs.md)

### `bits`

```
 *
 * Action is a bitmask consisting of CURLPAUSE_* bits in curl/curl.h
 *
```

[↑ Back to docs](easy_c_docs.md)

### `bitwise`

```
/**
 * curl_global_init() globally initializes curl given a bitwise set of the
 * different features of what to initialize.
```

[↑ Back to docs](easy_c_docs.md)

### `blob`

```
  enum dupstring i;
  enum dupblob j;

```

[↑ Back to docs](easy_c_docs.md)

### `blobs`

```
  memset(dst->set.str, 0, STRING_LAST * sizeof(char *));
  memset(dst->set.blobs, 0, BLOB_LAST * sizeof(struct curl_blob *));

```

[↑ Back to docs](easy_c_docs.md)

### `blocking`

```
 *
 * Runs a transfer in a blocking manner using the events-based API
 */
```

[↑ Back to docs](easy_c_docs.md)

### `bool`

```
 */
static CURLcode global_init(long flags, bool memoryfuncs)
{
```

[↑ Back to docs](easy_c_docs.md)

### `both`

```

  /* first switch off both pause bits then set the new pause bits */
  newstate = (k->keepon &~ (KEEP_RECV_PAUSE| KEEP_SEND_PAUSE)) |
```

[↑ Back to docs](easy_c_docs.md)

### `break`

```
      }
      break;
    }
```

[↑ Back to docs](easy_c_docs.md)

### `briefly`

```

  /* briefly attach for action */
  Curl_attach_connection(data, conn);
```

[↑ Back to docs](easy_c_docs.md)

### `buffer`

```

  if(data->set.errorbuffer)
    /* clear this as early as possible */
```

[↑ Back to docs](easy_c_docs.md)

### `buffer_size`

```
   */
  outcurl->set.buffer_size = data->set.buffer_size;

```

[↑ Back to docs](easy_c_docs.md)

### `buffers`

```
  /*
   * We setup a few buffers we need. We should probably make them
   * get setup on-demand in the code, as that would probably decrease
```

[↑ Back to docs](easy_c_docs.md)

### `buflen`

```
 */
CURLcode curl_easy_recv(struct Curl_easy *data, void *buffer, size_t buflen,
                        size_t *n)
```

[↑ Back to docs](easy_c_docs.md)

### `built`

```
#else /* DEBUGBUILD */
/* when not built with debug, this function does not exist */
#define easy_events(x) CURLE_NOT_BUILT_IN
```

[↑ Back to docs](easy_c_docs.md)

### `bump`

```
  if(initialized) {
    /* Already initialized, do not do it again, but bump the variable anyway to
       work like curl_global_init() and require th...
```

[↑ Back to docs](easy_c_docs.md)

### `bundle`

```
  if(!result && !data->state.done && keep_changed)
    /* This transfer may have been moved in or out of the bundle, update the
       corresponding s...
```

[↑ Back to docs](easy_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_c_docs.md)


## C

### `CONCEPT`

```
 *
 * CONCEPT: This function creates a multi handle, adds the easy handle to it,
 * runs curl_multi_perform() until the transfer is done, then detache...
```

[↑ Back to docs](easy_c_docs.md)

### `CONNCHECK_KEEPALIVE`

```
    /* Do a protocol-specific keepalive check on the connection. */
    conn->handler->connection_check(data, conn, CONNCHECK_KEEPALIVE);
  }
```

[↑ Back to docs](easy_c_docs.md)

### `CONNECT_ONLY`

```

  /* only allow these to be called on handles with CURLOPT_CONNECT_ONLY */
  if(!data->set.connect_only) {
```

[↑ Back to docs](easy_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_c_docs.md)

### `CURLEASY_MAGIC_NUMBER`

```

  outcurl->magic = CURLEASY_MAGIC_NUMBER;

```

[↑ Back to docs](easy_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
      if(Curl_update_timer(data->multi)) {
        result = CURLE_ABORTED_BY_CALLBACK;
        goto out;
```

[↑ Back to docs](easy_c_docs.md)

### `CURLE_AGAIN`

```

  if(result && result != CURLE_AGAIN)
    return CURLE_SEND_ERROR;
```

[↑ Back to docs](easy_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
         something suitably generic */
      CURLE_BAD_FUNCTION_ARGUMENT;
  }
```

[↑ Back to docs](easy_c_docs.md)

### `CURLE_FAILED_INIT`

```
  initialized--; /* undo the increase */
  return CURLE_FAILED_INIT;
}
```

[↑ Back to docs](easy_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
/* when not built with debug, this function does not exist */
#define easy_events(x) CURLE_NOT_BUILT_IN
#endif
```

[↑ Back to docs](easy_c_docs.md)

### `CURLE_OK`

```
  if(initialized++)
    return CURLE_OK;

```

[↑ Back to docs](easy_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
      else
        return CURLE_OUT_OF_MEMORY;
    }
```

[↑ Back to docs](easy_c_docs.md)

### `CURLE_RECURSIVE_API_CALL`

```
  if(multi->in_callback)
    return CURLE_RECURSIVE_API_CALL;

```

[↑ Back to docs](easy_c_docs.md)

### `CURLE_SEND_ERROR`

```
  if(result && result != CURLE_AGAIN)
    return CURLE_SEND_ERROR;
  return result;
```

[↑ Back to docs](easy_c_docs.md)

### `CURLE_UNRECOVERABLE_POLL`

```
    if(pollrc < 0)
      return CURLE_UNRECOVERABLE_POLL;

```

[↑ Back to docs](easy_c_docs.md)

### `CURLE_UNSUPPORTED_PROTOCOL`

```
    failf(data, "CONNECT_ONLY is required");
    return CURLE_UNSUPPORTED_PROTOCOL;
  }
```

[↑ Back to docs](easy_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
    if(mcode)
      return CURLE_URL_MALFORMAT;

```

[↑ Back to docs](easy_c_docs.md)

### `CURLINFO`

```
#undef curl_easy_getinfo
CURLcode curl_easy_getinfo(struct Curl_easy *data, CURLINFO info, ...)
{
```

[↑ Back to docs](easy_c_docs.md)

### `CURLMOPT_MAXCONNECTS`

```
  /* Copy the MAXCONNECTS option to the multi handle */
  curl_multi_setopt(multi, CURLMOPT_MAXCONNECTS, (long)data->set.maxconnects);

```

[↑ Back to docs](easy_c_docs.md)

### `CURLMOPT_SOCKETDATA`

```
  curl_multi_setopt(multi, CURLMOPT_SOCKETFUNCTION, events_socket);
  curl_multi_setopt(multi, CURLMOPT_SOCKETDATA, ev);
}
```

[↑ Back to docs](easy_c_docs.md)

### `CURLMOPT_SOCKETFUNCTION`

```
  /* socket callback */
  curl_multi_setopt(multi, CURLMOPT_SOCKETFUNCTION, events_socket);
  curl_multi_setopt(multi, CURLMOPT_SOCKETDATA, ev);
```

[↑ Back to docs](easy_c_docs.md)

### `CURLMOPT_TIMERDATA`

```
  curl_multi_setopt(multi, CURLMOPT_TIMERFUNCTION, events_timer);
  curl_multi_setopt(multi, CURLMOPT_TIMERDATA, ev);

```

[↑ Back to docs](easy_c_docs.md)

### `CURLMOPT_TIMERFUNCTION`

```
  /* timer callback */
  curl_multi_setopt(multi, CURLMOPT_TIMERFUNCTION, events_timer);
  curl_multi_setopt(multi, CURLMOPT_TIMERDATA, ev);
```

[↑ Back to docs](easy_c_docs.md)

### `CURLM_OK`

```
  bool done = FALSE;
  CURLMcode mcode = CURLM_OK;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](easy_c_docs.md)

### `CURLM_OUT_OF_MEMORY`

```
  if(mcode) {
    result = (mcode == CURLM_OUT_OF_MEMORY) ? CURLE_OUT_OF_MEMORY :
      /* The other multi errors should never happen, so return
```

[↑ Back to docs](easy_c_docs.md)

### `CURLMcode`

```
  bool done = FALSE;
  CURLMcode mcode = CURLM_OK;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](easy_c_docs.md)

### `CURLMsg`

```
  while(!done) {
    CURLMsg *msg;
    struct socketmonitor *m;
```

[↑ Back to docs](easy_c_docs.md)

### `CURLOPT_CONNECT_ONLY`

```

  /* only allow these to be called on handles with CURLOPT_CONNECT_ONLY */
  if(!data->set.connect_only) {
```

[↑ Back to docs](easy_c_docs.md)

### `CURLPAUSE_`

```
 *
 * Action is a bitmask consisting of CURLPAUSE_* bits in curl/curl.h
 *
```

[↑ Back to docs](easy_c_docs.md)

### `CURLPAUSE_RECV`

```
  newstate = (k->keepon &~ (KEEP_RECV_PAUSE| KEEP_SEND_PAUSE)) |
    ((action & CURLPAUSE_RECV)?KEEP_RECV_PAUSE:0) |
    ((action & CURLPAUSE_SEND)?KE...
```

[↑ Back to docs](easy_c_docs.md)

### `CURLPAUSE_SEND`

```
    ((action & CURLPAUSE_RECV)?KEEP_RECV_PAUSE:0) |
    ((action & CURLPAUSE_SEND)?KEEP_SEND_PAUSE:0);

```

[↑ Back to docs](easy_c_docs.md)

### `CURLRES_ASYNCH`

```

#ifdef CURLRES_ASYNCH
  /* Clone the resolver handle, if present, for the new handle */
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_CSELECT_`

```
 *
 * convert from poll() bit definitions to libcurl's CURL_CSELECT_* ones
 */
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_CSELECT_ERR`

```
  if(pollmask & POLLERR)
    omask |= CURL_CSELECT_ERR;
  return omask;
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_CSELECT_IN`

```
  if(pollmask & POLLIN)
    omask |= CURL_CSELECT_IN;
  if(pollmask & POLLOUT)
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_CSELECT_OUT`

```
  if(pollmask & POLLOUT)
    omask |= CURL_CSELECT_OUT;
  if(pollmask & POLLERR)
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_DISABLE_ALTSVC`

```

#ifndef CURL_DISABLE_ALTSVC
  if(data->asi) {
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_DISABLE_COOKIES`

```

#ifndef CURL_DISABLE_COOKIES
  outcurl->state.cookielist = NULL;
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_DIGEST_AUTH)
  Curl_http_auth_cleanup_digest(data);
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_DISABLE_HSTS`

```
#endif
#ifndef CURL_DISABLE_HSTS
  if(data->hsts) {
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_DIGEST_AUTH)
  Curl_http_auth_cleanup_digest(data);
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
{
#ifndef CURL_DISABLE_VERBOSE_STRINGS
  CURLcode result;
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_FORMAT_SOCKET_T`

```
        m = nxt;
        infof(easy, "socket cb: socket %" CURL_FORMAT_SOCKET_T
              " REMOVED", s);
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_GLOBAL_DEFAULT`

```
  if(!initialized) {
    result = global_init(CURL_GLOBAL_DEFAULT, TRUE);
    if(result) {
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_GLOBAL_INIT`

```
#ifdef DEBUGBUILD
  if(getenv("CURL_GLOBAL_INIT"))
    /* alloc data that will leak if *cleanup() is not called! */
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_MAX_HTTP_HEADER`

```

  Curl_dyn_init(&outcurl->state.headerb, CURL_MAX_HTTP_HEADER);

```

[↑ Back to docs](easy_c_docs.md)

### `CURL_POLL_`

```
 *
 * convert from libcurl' CURL_POLL_* bit definitions to poll()'s
 */
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_POLL_IN`

```
  short omask = 0;
  if(pollmask & CURL_POLL_IN)
    omask |= POLLIN;
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_POLL_OUT`

```
    omask |= POLLIN;
  if(pollmask & CURL_POLL_OUT)
    omask |= POLLOUT;
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_POLL_REMOVE`

```

      if(what == CURL_POLL_REMOVE) {
        struct socketmonitor *nxt = m->next;
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_SIMPLE_LOCK_INIT`

```

static curl_simple_lock s_lock = CURL_SIMPLE_LOCK_INIT;
#define global_init_lock() curl_simple_lock_lock(&s_lock)
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_SOCKET_BAD`

```

  if(sfd == CURL_SOCKET_BAD) {
    failf(data, "Failed to get recent socket");
```

[↑ Back to docs](easy_c_docs.md)

### `CURL_SOCKET_TIMEOUT`

```
      /* fprintf(stderr, "call curl_multi_socket_action(TIMEOUT)\n"); */
      mcode = curl_multi_socket_action(multi, CURL_SOCKET_TIMEOUT, 0,
       ...
```

[↑ Back to docs](easy_c_docs.md)

### `CURLcode`

```
 */
static CURLcode global_init(long flags, bool memoryfuncs)
{
```

[↑ Back to docs](easy_c_docs.md)

### `CURLsslset`

```
 */
CURLsslset curl_global_sslset(curl_sslbackend id, const char *name,
                              const curl_ssl_backend ***avail)
```

[↑ Back to docs](easy_c_docs.md)

### `Call`

```

  /* Call the actual init function, but without setting */
  result = global_init(flags, FALSE);
```

[↑ Back to docs](easy_c_docs.md)

### `Callback`

```
 *
 * Callback that gets called with a new value when the timeout should be
 * updated.
```

[↑ Back to docs](easy_c_docs.md)

### `Clone`

```
#ifdef CURLRES_ASYNCH
  /* Clone the resolver handle, if present, for the new handle */
  if(Curl_resolver_duphandle(outcurl,
```

[↑ Back to docs](easy_c_docs.md)

### `Convert`

```
        /* The socket 's' is already being monitored, update the activity
           mask. Convert from libcurl bitmask to the poll one. */
        m-...
```

[↑ Back to docs](easy_c_docs.md)

### `Copy`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easy_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_altsvc_cleanup`

```
    Curl_dyn_free(&outcurl->state.headerb);
    Curl_altsvc_cleanup(&outcurl->asi);
    Curl_hsts_cleanup(&outcurl->hsts);
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_altsvc_init`

```
  if(data->asi) {
    outcurl->asi = Curl_altsvc_init();
    if(!outcurl->asi)
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_altsvc_load`

```
    if(outcurl->set.str[STRING_ALTSVC])
      (void)Curl_altsvc_load(outcurl->asi, outcurl->set.str[STRING_ALTSVC]);
  }
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_amiga_cleanup`

```

  Curl_amiga_cleanup();

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_amiga_init`

```

  if(Curl_amiga_init()) {
    DEBUGF(fprintf(stderr, "Error: Curl_amiga_init failed\n"));
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_attach_connection`

```
       needs to be reattached */
    Curl_attach_connection(data, c);

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_ccalloc`

```
curl_strdup_callback Curl_cstrdup = (curl_strdup_callback)system_strdup;
curl_calloc_callback Curl_ccalloc = (curl_calloc_callback)calloc;
#if defined...
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_cfree`

```
curl_malloc_callback Curl_cmalloc = (curl_malloc_callback)malloc;
curl_free_callback Curl_cfree = (curl_free_callback)free;
curl_realloc_callback Curl...
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_close`

```
    sigpipe_ignore(data, &pipe_st);
    Curl_close(&data);
    sigpipe_restore(&pipe_st);
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_cmalloc`

```
 */
curl_malloc_callback Curl_cmalloc = (curl_malloc_callback)malloc;
curl_free_callback Curl_cfree = (curl_free_callback)free;
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_conn_ev_data_pause`

```
  if(!(k->keepon & KEEP_RECV_PAUSE) && Curl_cwriter_is_paused(data)) {
    Curl_conn_ev_data_pause(data, FALSE);
    result = Curl_cwriter_unpause(dat...
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_conn_keep_alive`

```
    /* Do the generic action on the FIRSTSOCKET filter chain */
    Curl_conn_keep_alive(data, conn, FIRSTSOCKET);
  }
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_conn_recv`

```
  *n = 0;
  result = Curl_conn_recv(data, FIRSTSOCKET, buffer, buflen, &n1);

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_conn_send`

```
  sigpipe_ignore(data, &pipe_st);
  result = Curl_conn_send(data, FIRSTSOCKET, buffer, buflen, n);
  sigpipe_restore(&pipe_st);
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_conncache_foreach`

```
/*
 * Wrapper to call functions in Curl_conncache_foreach()
 *
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_connect_only_attach`

```
#ifdef USE_WEBSOCKETS
CURLcode Curl_connect_only_attach(struct Curl_easy *data)
{
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_cookie_init`

```
       in the clone as well! */
    outcurl->cookies = Curl_cookie_init(outcurl, NULL, outcurl->cookies,
                                        data-...
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_creader_unpause`

```
  if(unpause_read) {
    result = Curl_creader_unpause(data);
    if(result)
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_crealloc`

```
curl_free_callback Curl_cfree = (curl_free_callback)free;
curl_realloc_callback Curl_crealloc = (curl_realloc_callback)realloc;
curl_strdup_callback C...
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_cstrdup`

```
curl_realloc_callback Curl_crealloc = (curl_realloc_callback)realloc;
curl_strdup_callback Curl_cstrdup = (curl_strdup_callback)system_strdup;
curl_ca...
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_cwcsdup`

```
#if defined(_WIN32) && defined(UNICODE)
curl_wcsdup_callback Curl_cwcsdup = Curl_wcsdup;
#endif
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_cwriter_is_paused`

```

  if(!(k->keepon & KEEP_RECV_PAUSE) && Curl_cwriter_is_paused(data)) {
    Curl_conn_ev_data_pause(data, FALSE);
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_cwriter_unpause`

```
    Curl_conn_ev_data_pause(data, FALSE);
    result = Curl_cwriter_unpause(data);
  }
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_detach_connection`

```
  }
  Curl_detach_connection(data);

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_dyn_free`

```
#endif
    Curl_dyn_free(&outcurl->state.headerb);
    Curl_altsvc_cleanup(&outcurl->asi);
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_dyn_init`

```

  Curl_dyn_init(&outcurl->state.headerb, CURL_MAX_HTTP_HEADER);

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_easy`

```
 */
struct Curl_easy *curl_easy_init(void)
{
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_expire`

```
  if(not_all_paused) {
    Curl_expire(data, 0, EXPIRE_RUN_NOW);
    /* reset the too-slow time keeper */
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_freeset`

```
    Curl_hsts_cleanup(&outcurl->hsts);
    Curl_freeset(outcurl);
    free(outcurl);
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_getconnectinfo`

```
#include "sendf.h" /* for failf function prototype */
#include "connect.h" /* for Curl_getconnectinfo */
#include "slist.h"
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_getinfo`

```

  result = Curl_getinfo(data, info, paramp);

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_hsts_cleanup`

```
    Curl_altsvc_cleanup(&outcurl->asi);
    Curl_hsts_cleanup(&outcurl->hsts);
    Curl_freeset(outcurl);
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_hsts_init`

```
  if(data->hsts) {
    outcurl->hsts = Curl_hsts_init();
    if(!outcurl->hsts)
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_hsts_loadcb`

```
                               outcurl->hsts, outcurl->set.str[STRING_HSTS]);
    (void)Curl_hsts_loadcb(outcurl, outcurl->hsts);
  }
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_hsts_loadfile`

```
    if(outcurl->set.str[STRING_HSTS])
      (void)Curl_hsts_loadfile(outcurl,
                               outcurl->hsts, outcurl->set.str[STRING_HS...
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_http_auth_cleanup_digest`

```
#if !defined(CURL_DISABLE_HTTP) && !defined(CURL_DISABLE_DIGEST_AUTH)
  Curl_http_auth_cleanup_digest(data);
#endif
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_init_sslset_nolock`

```

  rc = Curl_init_sslset_nolock(id, name, avail);

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_init_userdefined`

```
  memset(&data->set, 0, sizeof(struct UserDefined));
  (void)Curl_init_userdefined(data);

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_initinfo`

```

  Curl_initinfo(outcurl);

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_is_in_callback`

```

  if(Curl_is_in_callback(data))
    recursive = TRUE;
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_macos_init`

```

  if(Curl_macos_init()) {
    DEBUGF(fprintf(stderr, "Error: Curl_macos_init failed\n"));
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_memdup`

```
    else
      /* postfieldsize is curl_off_t, Curl_memdup() takes a size_t ... */
      dst->set.str[i] = Curl_memdup(src->set.str[i],
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_mime_duppart`

```
  /* Duplicate mime data. */
  result = Curl_mime_duppart(dst, &dst->set.mimepost, &src->set.mimepost);

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_mime_initpart`

```
  dst->set = src->set;
  Curl_mime_initpart(&dst->set.mimepost);

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_multi`

```

static int events_timer(struct Curl_multi *multi,    /* multi handle */
                        long timeout_ms, /* see above */
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_multi_handle`

```
       to it, so make it use minimal hashes */
    multi = Curl_multi_handle(1, 3, 7);
    if(!multi)
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_now`

```
    /* get the time stamp to use to figure out how long poll takes */
    before = Curl_now();

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_open`

```
  /* We use curl_open() with undefined URL so far */
  result = Curl_open(&data);
  if(result) {
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_poll`

```
    /* wait for activity or timeout */
    pollrc = Curl_poll(fds, (unsigned int)numfds, ev->ms);
    if(pollrc < 0)
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_readwrite`

```
  /* Unpausing writes is detected on the next run in
   * transfer.c:Curl_readwrite(). This is because this may result
   * in a transfer error if the...
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_req_hard_reset`

```
{
  Curl_req_hard_reset(&data->req, data);

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_resolver_duphandle`

```
  /* Clone the resolver handle, if present, for the new handle */
  if(Curl_resolver_duphandle(outcurl,
                             &outcurl->state.a...
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_resolver_global_cleanup`

```
  Curl_ssl_cleanup();
  Curl_resolver_global_cleanup();

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_resolver_global_init`

```

  if(Curl_resolver_global_init()) {
    DEBUGF(fprintf(stderr, "Error: resolver_global_init failed\n"));
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_senddata`

```
 */
CURLcode Curl_senddata(struct Curl_easy *data, const void *buffer,
                       size_t buflen, size_t *n)
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_set_dns_interface`

```

    rc = Curl_set_dns_interface(outcurl, data->set.str[STRING_DNS_INTERFACE]);
    if(rc && rc != CURLE_NOT_BUILT_IN)
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_set_dns_local_ip4`

```

    rc = Curl_set_dns_local_ip4(outcurl, data->set.str[STRING_DNS_LOCAL_IP4]);
    if(rc && rc != CURLE_NOT_BUILT_IN)
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_set_dns_local_ip6`

```

    rc = Curl_set_dns_local_ip6(outcurl, data->set.str[STRING_DNS_LOCAL_IP6]);
    if(rc && rc != CURLE_NOT_BUILT_IN)
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_set_dns_servers`

```

    rc = Curl_set_dns_servers(outcurl, data->set.str[STRING_DNS_SERVERS]);
    if(rc && rc != CURLE_NOT_BUILT_IN)
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_set_in_callback`

```
       to false again on exit */
    Curl_set_in_callback(data, TRUE);

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_setblobopt`

```
  for(j = (enum dupblob)0; j < BLOB_LAST; j++) {
    result = Curl_setblobopt(&dst->set.blobs[j], src->set.blobs[j]);
    if(result)
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_setstropt`

```
  for(i = (enum dupstring)0; i< STRING_LASTZEROTERMINATED; i++) {
    result = Curl_setstropt(&dst->set.str[i], src->set.str[i]);
    if(result)
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_slist_duplicate`

```
  if(data->state.cookielist) {
    outcurl->state.cookielist = Curl_slist_duplicate(data->state.cookielist);
    if(!outcurl->state.cookielist)
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_ssh_cleanup`

```

  Curl_ssh_cleanup();

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_ssh_init`

```

  if(Curl_ssh_init()) {
    DEBUGF(fprintf(stderr, "Error: Curl_ssh_init failed\n"));
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_ssl_cleanup`

```

  Curl_ssl_cleanup();
  Curl_resolver_global_cleanup();
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_ssl_init`

```

  if(!Curl_ssl_init()) {
    DEBUGF(fprintf(stderr, "Error: Curl_ssl_init failed\n"));
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_ssl_set_engine`

```
  if(outcurl->set.str[STRING_SSL_ENGINE]) {
    if(Curl_ssl_set_engine(outcurl, outcurl->set.str[STRING_SSL_ENGINE]))
      goto fail;
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_strdup`

```
#elif !defined(HAVE_STRDUP)
#define system_strdup Curl_strdup
#else
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_timediff`

```
         */
        timediff_t timediff = Curl_timediff(after, before);
        if(timediff > 0) {
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_trc_init`

```

  if(Curl_trc_init()) {
    DEBUGF(fprintf(stderr, "Error: Curl_trc_init failed\n"));
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_trc_opt`

```

  result = Curl_trc_opt(config);

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_update_timer`

```
    if(keep_changed && data->multi) {
      if(Curl_update_timer(data->multi)) {
        result = CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_updatesocket`

```
       corresponding socket callback, if used */
    result = Curl_updatesocket(data);

```

[↑ Back to docs](easy_c_docs.md)

### `Curl_wcsdup`

```
#if defined(_WIN32) && defined(UNICODE)
curl_wcsdup_callback Curl_cwcsdup = Curl_wcsdup;
#endif
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_win32_cleanup`

```
#ifdef _WIN32
  Curl_win32_cleanup(easy_init_flags);
#endif
```

[↑ Back to docs](easy_c_docs.md)

### `Curl_win32_init`

```

  if(Curl_win32_init(flags)) {
    DEBUGF(fprintf(stderr, "Error: win32_init failed\n"));
```

[↑ Back to docs](easy_c_docs.md)

### `cache`

```
 * function, the same multi handle must be reused so that the same pools and
 * caches can be used.
 *
```

[↑ Back to docs](easy_c_docs.md)

### `caches`

```
 * function, the same multi handle must be reused so that the same pools and
 * caches can be used.
 *
```

[↑ Back to docs](easy_c_docs.md)

### `call`

```
 * ways, but at this point it must be defined as the system-supplied strdup
 * so the callback pointer is initialized correctly.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `callback`

```
 * ways, but at this point it must be defined as the system-supplied strdup
 * so the callback pointer is initialized correctly.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `callbacks`

```
   * transfer.c:Curl_readwrite(). This is because this may result
   * in a transfer error if the application's callbacks fail */

```

[↑ Back to docs](easy_c_docs.md)

### `called`

```
 * If a memory-using function (like curl_getenv) is used before
 * curl_global_init() is called, we need to have these pointers set already.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `calloc`

```
curl_strdup_callback Curl_cstrdup = (curl_strdup_callback)system_strdup;
curl_calloc_callback Curl_ccalloc = (curl_calloc_callback)calloc;
#if defined...
```

[↑ Back to docs](easy_c_docs.md)

### `calls`

```
       work like curl_global_init() and require the same amount of cleanup
       calls. */
    initialized++;
```

[↑ Back to docs](easy_c_docs.md)

### `can`

```
 *
 * REALITY: it cannot just create and destroy the multi handle that easily. It
 * needs to keep it around since if this easy handle is used again b...
```

[↑ Back to docs](easy_c_docs.md)

### `cannot`

```
 *
 * REALITY: it cannot just create and destroy the multi handle that easily. It
 * needs to keep it around since if this easy handle is used again b...
```

[↑ Back to docs](easy_c_docs.md)

### `care`

```

    /* we do not really care about the "msgs_in_queue" value returned in the
       second argument */
```

[↑ Back to docs](easy_c_docs.md)

### `case`

```

  /* set memory functions before global_init() in case it wants memory
     functions */
```

[↑ Back to docs](easy_c_docs.md)

### `cfilters`

```
#include "select.h"
#include "cfilters.h"
#include "sendf.h" /* for failf function prototype */
```

[↑ Back to docs](easy_c_docs.md)

### `chain`

```
  else {
    /* Do the generic action on the FIRSTSOCKET filter chain */
    Curl_conn_keep_alive(data, conn, FIRSTSOCKET);
```

[↑ Back to docs](easy_c_docs.md)

### `changes`

```
      data->state.select_bits |= CURL_CSELECT_IN;
    /* On changes, tell application to update its timers. */
    if(keep_changed && data->multi) {
```

[↑ Back to docs](easy_c_docs.md)

### `char`

```
#ifdef DEBUGBUILD
static char *leakpointer;
#endif
```

[↑ Back to docs](easy_c_docs.md)

### `check`

```
      f->revents = 0;
      /* fprintf(stderr, "poll() %d check socket %d\n", numfds, f->fd); */
      f++;
```

[↑ Back to docs](easy_c_docs.md)

### `cleaned`

```
 * curl_global_cleanup() globally cleanups curl, uses the value of
 * "easy_init_flags" to determine what needs to be cleaned up and what does
 * not.
```

[↑ Back to docs](easy_c_docs.md)

### `cleaning`

```
/*
 * curl_easy_cleanup() is the external interface to cleaning/freeing the given
 * easy handle.
```

[↑ Back to docs](easy_c_docs.md)

### `cleanup`

```

/* true globals -- for curl_global_init() and curl_global_cleanup() */
static unsigned int  initialized;
```

[↑ Back to docs](easy_c_docs.md)

### `cleanups`

```
/**
 * curl_global_cleanup() globally cleanups curl, uses the value of
 * "easy_init_flags" to determine what needs to be cleaned up and what does
```

[↑ Back to docs](easy_c_docs.md)

### `clear`

```
  if(data->set.errorbuffer)
    /* clear this as early as possible */
    data->set.errorbuffer[0] = 0;
```

[↑ Back to docs](easy_c_docs.md)

### `clone`

```
    /* If cookies are enabled in the parent handle, we enable them
       in the clone as well! */
    outcurl->cookies = Curl_cookie_init(outcurl, NU...
```

[↑ Back to docs](easy_c_docs.md)

### `code`

```
 */
static CURLcode global_init(long flags, bool memoryfuncs)
{
```

[↑ Back to docs](easy_c_docs.md)

### `common`

```
  if(data->multi_easy) {
    /* Use the common function to keep connections alive. */
    return upkeep(&data->multi_easy->conn_cache, data);
```

[↑ Back to docs](easy_c_docs.md)

### `completely`

```

  /* If not completely pausing both directions now, run again in any case. */
  if(not_all_paused) {
```

[↑ Back to docs](easy_c_docs.md)

### `complicated`

```
/*
 * strdup (and other memory functions) is redefined in complicated
 * ways, but at this point it must be defined as the system-supplied strdup
```

[↑ Back to docs](easy_c_docs.md)

### `config`

```
 */
CURLcode curl_global_trace(const char *config)
{
```

[↑ Back to docs](easy_c_docs.md)

### `conn`

```
#include "sendf.h" /* for failf function prototype */
#include "connect.h" /* for Curl_getconnectinfo */
#include "slist.h"
```

[↑ Back to docs](easy_c_docs.md)

### `conn_cache`

```
  /* the connection cache is setup on demand */
  outcurl->state.conn_cache = NULL;
  outcurl->state.lastconnect_id = -1;
```

[↑ Back to docs](easy_c_docs.md)

### `conn_upkeep`

```
 */
static int conn_upkeep(struct Curl_easy *data,
                       struct connectdata *conn,
```

[↑ Back to docs](easy_c_docs.md)

### `conncache`

```
/*
 * Wrapper to call functions in Curl_conncache_foreach()
 *
```

[↑ Back to docs](easy_c_docs.md)

### `connect`

```
#include "sendf.h" /* for failf function prototype */
#include "connect.h" /* for Curl_getconnectinfo */
#include "slist.h"
```

[↑ Back to docs](easy_c_docs.md)

### `connect_only`

```
  /* only allow these to be called on handles with CURLOPT_CONNECT_ONLY */
  if(!data->set.connect_only) {
    failf(data, "CONNECT_ONLY is required")...
```

[↑ Back to docs](easy_c_docs.md)

### `connectdata`

```
static CURLcode easy_connection(struct Curl_easy *data,
                                struct connectdata **connp)
{
```

[↑ Back to docs](easy_c_docs.md)

### `connected`

```
/*
 * Receives data from the connected socket. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](easy_c_docs.md)

### `connection`

```

  /* the connection cache is setup on demand */
  outcurl->state.conn_cache = NULL;
```

[↑ Back to docs](easy_c_docs.md)

### `connection_check`

```
  Curl_attach_connection(data, conn);
  if(conn->handler->connection_check) {
    /* Do a protocol-specific keepalive check on the connection. */
```

[↑ Back to docs](easy_c_docs.md)

### `connections`

```
  if(data->multi_easy) {
    /* Use the common function to keep connections alive. */
    return upkeep(&data->multi_easy->conn_cache, data);
```

[↑ Back to docs](easy_c_docs.md)

### `connp`

```
static CURLcode easy_connection(struct Curl_easy *data,
                                struct connectdata **connp)
{
```

[↑ Back to docs](easy_c_docs.md)

### `consisting`

```
 *
 * Action is a bitmask consisting of CURLPAUSE_* bits in curl/curl.h
 *
```

[↑ Back to docs](easy_c_docs.md)

### `const`

```
 */
CURLcode curl_global_trace(const char *config)
{
```

[↑ Back to docs](easy_c_docs.md)

### `continue`

```
  if(!GOOD_EASY_HANDLE(data) || !data->conn)
    /* crazy input, do not continue */
    return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](easy_c_docs.md)

### `convert`

```
 *
 * convert from poll() bit definitions to libcurl's CURL_CSELECT_* ones
 */
```

[↑ Back to docs](easy_c_docs.md)

### `cookie_engine`

```
  outcurl->state.cookielist = NULL;
  if(data->cookies && data->state.cookie_engine) {
    /* If cookies are enabled in the parent handle, we enable t...
```

[↑ Back to docs](easy_c_docs.md)

### `cookielist`

```
#ifndef CURL_DISABLE_COOKIES
  outcurl->state.cookielist = NULL;
  if(data->cookies && data->state.cookie_engine) {
```

[↑ Back to docs](easy_c_docs.md)

### `cookies`

```
  outcurl->state.cookielist = NULL;
  if(data->cookies && data->state.cookie_engine) {
    /* If cookies are enabled in the parent handle, we enable t...
```

[↑ Back to docs](easy_c_docs.md)

### `cookiesession`

```
    outcurl->cookies = Curl_cookie_init(outcurl, NULL, outcurl->cookies,
                                        data->set.cookiesession);
    if(!out...
```

[↑ Back to docs](easy_c_docs.md)

### `copied`

```
  /* Reinitialize an SSL engine for the new handle
   * note: the engine name has already been copied by dupset */
  if(outcurl->set.str[STRING_SSL_EN...
```

[↑ Back to docs](easy_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easy_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_c_docs.md)

### `correctly`

```
 * ways, but at this point it must be defined as the system-supplied strdup
 * so the callback pointer is initialized correctly.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `corresponding`

```
    /* This transfer may have been moved in or out of the bundle, update the
       corresponding socket callback, if used */
    result = Curl_update...
```

[↑ Back to docs](easy_c_docs.md)

### `counter`

```
  data->state.current_speed = -1; /* init to negative == impossible */
  data->state.retrycount = 0;     /* reset the retry counter */

```

[↑ Back to docs](easy_c_docs.md)

### `crazy`

```
  if(!GOOD_EASY_HANDLE(data) || !data->conn)
    /* crazy input, do not continue */
    return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](easy_c_docs.md)

### `create`

```
 *
 * CONCEPT: This function creates a multi handle, adds the easy handle to it,
 * runs curl_multi_perform() until the transfer is done, then detache...
```

[↑ Back to docs](easy_c_docs.md)

### `creates`

```
 *
 * CONCEPT: This function creates a multi handle, adds the easy handle to it,
 * runs curl_multi_perform() until the transfer is done, then detache...
```

[↑ Back to docs](easy_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_c_docs.md)

### `curl_blob`

```
  memset(dst->set.str, 0, STRING_LAST * sizeof(char *));
  memset(dst->set.blobs, 0, BLOB_LAST * sizeof(struct curl_blob *));

```

[↑ Back to docs](easy_c_docs.md)

### `curl_calloc_callback`

```
curl_strdup_callback Curl_cstrdup = (curl_strdup_callback)system_strdup;
curl_calloc_callback Curl_ccalloc = (curl_calloc_callback)calloc;
#if defined...
```

[↑ Back to docs](easy_c_docs.md)

### `curl_easy_cleanup`

```
/*
 * curl_easy_cleanup() is the external interface to cleaning/freeing the given
 * easy handle.
```

[↑ Back to docs](easy_c_docs.md)

### `curl_easy_duphandle`

```
/*
 * curl_easy_duphandle() is an external interface to allow duplication of a
 * given input easy handle. The returned handle will be a new working h...
```

[↑ Back to docs](easy_c_docs.md)

### `curl_easy_getinfo`

```
/*
 * curl_easy_getinfo() is an external interface that allows an app to retrieve
 * information from a performed transfer and similar.
```

[↑ Back to docs](easy_c_docs.md)

### `curl_easy_init`

```
/*
 * curl_easy_init() is the external interface to alloc, setup and init an
 * easy handle that is returned. If anything goes wrong, NULL is returned...
```

[↑ Back to docs](easy_c_docs.md)

### `curl_easy_pause`

```
/*
 * curl_easy_pause() allows an application to pause or unpause a specific
 * transfer and direction. This function sets the full new state for the
```

[↑ Back to docs](easy_c_docs.md)

### `curl_easy_perform`

```
/*
 * curl_easy_perform() is the external interface that performs a blocking
 * transfer as previously setup.
```

[↑ Back to docs](easy_c_docs.md)

### `curl_easy_perform_ev`

```
/*
 * curl_easy_perform_ev() is the external interface that performs a blocking
 * transfer using the event-based API internally.
```

[↑ Back to docs](easy_c_docs.md)

### `curl_easy_recv`

```
 */
CURLcode curl_easy_recv(struct Curl_easy *data, void *buffer, size_t buflen,
                        size_t *n)
```

[↑ Back to docs](easy_c_docs.md)

### `curl_easy_reset`

```
/*
 * curl_easy_reset() is an external interface that allows an app to re-
 * initialize a session handle to the default values.
```

[↑ Back to docs](easy_c_docs.md)

### `curl_easy_send`

```
 *
 * This is the private internal version of curl_easy_send()
 */
```

[↑ Back to docs](easy_c_docs.md)

### `curl_easy_upkeep`

```
 */
CURLcode curl_easy_upkeep(struct Curl_easy *data)
{
```

[↑ Back to docs](easy_c_docs.md)

### `curl_free_callback`

```
curl_malloc_callback Curl_cmalloc = (curl_malloc_callback)malloc;
curl_free_callback Curl_cfree = (curl_free_callback)free;
curl_realloc_callback Curl...
```

[↑ Back to docs](easy_c_docs.md)

### `curl_getenv`

```
/*
 * If a memory-using function (like curl_getenv) is used before
 * curl_global_init() is called, we need to have these pointers set already.
```

[↑ Back to docs](easy_c_docs.md)

### `curl_global_cleanup`

```

/* true globals -- for curl_global_init() and curl_global_cleanup() */
static unsigned int  initialized;
```

[↑ Back to docs](easy_c_docs.md)

### `curl_global_init`

```

/* true globals -- for curl_global_init() and curl_global_cleanup() */
static unsigned int  initialized;
```

[↑ Back to docs](easy_c_docs.md)

### `curl_global_init_mem`

```
/*
 * curl_global_init_mem() globally initializes curl and also registers the
 * user provided callback routines.
```

[↑ Back to docs](easy_c_docs.md)

### `curl_global_sslset`

```
/*
 * curl_global_sslset() globally initializes the SSL backend to use.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `curl_global_trace`

```
/**
 * curl_global_trace() globally initializes curl logging.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `curl_malloc_callback`

```
 */
curl_malloc_callback Curl_cmalloc = (curl_malloc_callback)malloc;
curl_free_callback Curl_cfree = (curl_free_callback)free;
```

[↑ Back to docs](easy_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](easy_c_docs.md)

### `curl_multi_add_handle`

```
  data->multi_easy = NULL; /* pretend it does not exist */
  mcode = curl_multi_add_handle(multi, data);
  if(mcode) {
```

[↑ Back to docs](easy_c_docs.md)

### `curl_multi_cleanup`

```
  if(mcode) {
    curl_multi_cleanup(multi);
    if(mcode == CURLM_OUT_OF_MEMORY)
```

[↑ Back to docs](easy_c_docs.md)

### `curl_multi_info_read`

```
       second argument */
    msg = curl_multi_info_read(multi, &pollrc);
    if(msg) {
```

[↑ Back to docs](easy_c_docs.md)

### `curl_multi_perform`

```
    if(!mcode)
      mcode = curl_multi_perform(multi, &still_running);

```

[↑ Back to docs](easy_c_docs.md)

### `curl_multi_poll`

```

    mcode = curl_multi_poll(multi, NULL, 0, 1000, NULL);

```

[↑ Back to docs](easy_c_docs.md)

### `curl_multi_remove_handle`

```
  /* this struct is made static to allow it to be used after this function
     returns and curl_multi_remove_handle() is called */
  static struct ev...
```

[↑ Back to docs](easy_c_docs.md)

### `curl_multi_setopt`

```
  /* timer callback */
  curl_multi_setopt(multi, CURLMOPT_TIMERFUNCTION, events_timer);
  curl_multi_setopt(multi, CURLMOPT_TIMERDATA, ev);
```

[↑ Back to docs](easy_c_docs.md)

### `curl_multi_socket_action`

```
      ev->ms = 0;
      /* fprintf(stderr, "call curl_multi_socket_action(TIMEOUT)\n"); */
      mcode = curl_multi_socket_action(multi, CURL_SOCKET_T...
```

[↑ Back to docs](easy_c_docs.md)

### `curl_off_t`

```
    else
      /* postfieldsize is curl_off_t, Curl_memdup() takes a size_t ... */
      dst->set.str[i] = Curl_memdup(src->set.str[i],
```

[↑ Back to docs](easy_c_docs.md)

### `curl_open`

```

  /* We use curl_open() with undefined URL so far */
  result = Curl_open(&data);
```

[↑ Back to docs](easy_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](easy_c_docs.md)

### `curl_realloc_callback`

```
curl_free_callback Curl_cfree = (curl_free_callback)free;
curl_realloc_callback Curl_crealloc = (curl_realloc_callback)realloc;
curl_strdup_callback C...
```

[↑ Back to docs](easy_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](easy_c_docs.md)

### `curl_simple_lock`

```

static curl_simple_lock s_lock = CURL_SIMPLE_LOCK_INIT;
#define global_init_lock() curl_simple_lock_lock(&s_lock)
```

[↑ Back to docs](easy_c_docs.md)

### `curl_simple_lock_lock`

```
static curl_simple_lock s_lock = CURL_SIMPLE_LOCK_INIT;
#define global_init_lock() curl_simple_lock_lock(&s_lock)
#define global_init_unlock() curl_si...
```

[↑ Back to docs](easy_c_docs.md)

### `curl_simple_lock_unlock`

```
#define global_init_lock() curl_simple_lock_lock(&s_lock)
#define global_init_unlock() curl_simple_lock_unlock(&s_lock)

```

[↑ Back to docs](easy_c_docs.md)

### `curl_socket_t`

```
static int events_socket(struct Curl_easy *easy,      /* easy handle */
                         curl_socket_t s, /* socket */
                       ...
```

[↑ Back to docs](easy_c_docs.md)

### `curl_ssl_backend`

```
CURLsslset curl_global_sslset(curl_sslbackend id, const char *name,
                              const curl_ssl_backend ***avail)
{
```

[↑ Back to docs](easy_c_docs.md)

### `curl_sslbackend`

```
 */
CURLsslset curl_global_sslset(curl_sslbackend id, const char *name,
                              const curl_ssl_backend ***avail)
```

[↑ Back to docs](easy_c_docs.md)

### `curl_strdup_callback`

```
curl_realloc_callback Curl_crealloc = (curl_realloc_callback)realloc;
curl_strdup_callback Curl_cstrdup = (curl_strdup_callback)system_strdup;
curl_ca...
```

[↑ Back to docs](easy_c_docs.md)

### `curl_wcsdup_callback`

```
#if defined(_WIN32) && defined(UNICODE)
curl_wcsdup_callback Curl_cwcsdup = Curl_wcsdup;
#endif
```

[↑ Back to docs](easy_c_docs.md)

### `curltime`

```
    int i;
    struct curltime before;
    struct curltime after;
```

[↑ Back to docs](easy_c_docs.md)

### `curlx_sotouz`

```
      dst->set.str[i] = Curl_memdup(src->set.str[i],
                                    curlx_sotouz(src->set.postfieldsize));
    if(!dst->set.str[i...
```

[↑ Back to docs](easy_c_docs.md)

### `current`

```
  data->progress.flags |= PGRS_HIDE;
  data->state.current_speed = -1; /* init to negative == impossible */
  data->state.retrycount = 0;     /* reset...
```

[↑ Back to docs](easy_c_docs.md)

### `current_speed`

```
  data->progress.flags |= PGRS_HIDE;
  data->state.current_speed = -1; /* init to negative == impossible */
  data->state.retrycount = 0;     /* reset...
```

[↑ Back to docs](easy_c_docs.md)


## D

### `DEBUG`

```

#ifdef DEBUGBUILD
static char *leakpointer;
```

[↑ Back to docs](easy_c_docs.md)

### `DEBUGBUILD`

```

#ifdef DEBUGBUILD
static char *leakpointer;
```

[↑ Back to docs](easy_c_docs.md)

### `DEBUGF`

```
  if(Curl_trc_init()) {
    DEBUGF(fprintf(stderr, "Error: Curl_trc_init failed\n"));
    goto fail;
```

[↑ Back to docs](easy_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easy_c_docs.md)

### `Duplicate`

```

  /* Duplicate mime data. */
  result = Curl_mime_duppart(dst, &dst->set.mimepost, &src->set.mimepost);
```

[↑ Back to docs](easy_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easy_c_docs.md)

### `data`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](easy_c_docs.md)

### `deal`

```

  /* Copy src->set into dst->set first, then deal with the strings
     afterwards */
```

[↑ Back to docs](easy_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](easy_c_docs.md)

### `decrease`

```
      if(!ev->msbump) {
        /* If nothing updated the timeout, we decrease it by the spent time.
         * If it was updated, it has the new time...
```

[↑ Back to docs](easy_c_docs.md)

### `default`

```
#if defined(_MSC_VER) && defined(_DLL)
#  pragma warning(default:4232) /* MSVC extension, dllimport identity */
#endif
```

[↑ Back to docs](easy_c_docs.md)

### `define`

```
static curl_simple_lock s_lock = CURL_SIMPLE_LOCK_INIT;
#define global_init_lock() curl_simple_lock_lock(&s_lock)
#define global_init_unlock() curl_si...
```

[↑ Back to docs](easy_c_docs.md)

### `defined`

```
/*
 * strdup (and other memory functions) is redefined in complicated
 * ways, but at this point it must be defined as the system-supplied strdup
```

[↑ Back to docs](easy_c_docs.md)

### `definitions`

```
 *
 * convert from poll() bit definitions to libcurl's CURL_CSELECT_* ones
 */
```

[↑ Back to docs](easy_c_docs.md)

### `demand`

```
   * We setup a few buffers we need. We should probably make them
   * get setup on-demand in the code, as that would probably decrease
   * the likel...
```

[↑ Back to docs](easy_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_c_docs.md)

### `dest`

```
 * runs curl_multi_perform() until the transfer is done, then detaches the
 * easy handle, destroys the multi handle and returns the easy handle's ret...
```

[↑ Back to docs](easy_c_docs.md)

### `destroy`

```
 * runs curl_multi_perform() until the transfer is done, then detaches the
 * easy handle, destroys the multi handle and returns the easy handle's ret...
```

[↑ Back to docs](easy_c_docs.md)

### `destroys`

```
 * runs curl_multi_perform() until the transfer is done, then detaches the
 * easy handle, destroys the multi handle and returns the easy handle's ret...
```

[↑ Back to docs](easy_c_docs.md)

### `detached`

```
  if(!data->conn)
    /* on first invoke, the transfer has been detached from the connection and
       needs to be reattached */
```

[↑ Back to docs](easy_c_docs.md)

### `detaches`

```
 * CONCEPT: This function creates a multi handle, adds the easy handle to it,
 * runs curl_multi_perform() until the transfer is done, then detaches t...
```

[↑ Back to docs](easy_c_docs.md)

### `detected`

```
                   data->mstate == MSTATE_RATELIMITING));
  /* Unpausing writes is detected on the next run in
   * transfer.c:Curl_readwrite(). This ...
```

[↑ Back to docs](easy_c_docs.md)

### `determine`

```
 * curl_global_cleanup() globally cleanups curl, uses the value of
 * "easy_init_flags" to determine what needs to be cleaned up and what does
 * not.
```

[↑ Back to docs](easy_c_docs.md)

### `different`

```
 * curl_global_init() globally initializes curl given a bitwise set of the
 * different features of what to initialize.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `direction`

```
 * curl_easy_pause() allows an application to pause or unpause a specific
 * transfer and direction. This function sets the full new state for the
 * ...
```

[↑ Back to docs](easy_c_docs.md)

### `directions`

```

  /* If not completely pausing both directions now, run again in any case. */
  if(not_all_paused) {
```

[↑ Back to docs](easy_c_docs.md)

### `disable`

```
#if defined(_MSC_VER) && defined(_DLL)
#  pragma warning(disable:4232) /* MSVC extension, dllimport identity */
#endif
```

[↑ Back to docs](easy_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_c_docs.md)

### `dllimport`

```
#if defined(_MSC_VER) && defined(_DLL)
#  pragma warning(disable:4232) /* MSVC extension, dllimport identity */
#endif
```

[↑ Back to docs](easy_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_c_docs.md)

### `does`

```
 * curl_global_cleanup() globally cleanups curl, uses the value of
 * "easy_init_flags" to determine what needs to be cleaned up and what does
 * not.
```

[↑ Back to docs](easy_c_docs.md)

### `done`

```
{
  bool done = FALSE;
  CURLMcode mcode = CURLM_OK;
```

[↑ Back to docs](easy_c_docs.md)

### `dst`

```

static CURLcode dupset(struct Curl_easy *dst, struct Curl_easy *src)
{
```

[↑ Back to docs](easy_c_docs.md)

### `dupblob`

```
  enum dupstring i;
  enum dupblob j;

```

[↑ Back to docs](easy_c_docs.md)

### `duplicate`

```

  /* duplicate all strings */
  for(i = (enum dupstring)0; i< STRING_LASTZEROTERMINATED; i++) {
```

[↑ Back to docs](easy_c_docs.md)

### `duplication`

```
/*
 * curl_easy_duphandle() is an external interface to allow duplication of a
 * given input easy handle. The returned handle will be a new working h...
```

[↑ Back to docs](easy_c_docs.md)

### `dupset`

```

static CURLcode dupset(struct Curl_easy *dst, struct Curl_easy *src)
{
```

[↑ Back to docs](easy_c_docs.md)

### `dupstring`

```
  CURLcode result = CURLE_OK;
  enum dupstring i;
  enum dupblob j;
```

[↑ Back to docs](easy_c_docs.md)

### `dynbuf`

```
#include "http2.h"
#include "dynbuf.h"
#include "altsvc.h"
```

[↑ Back to docs](easy_c_docs.md)


## E

### `EXPIRE_RUN_NOW`

```
  if(not_all_paused) {
    Curl_expire(data, 0, EXPIRE_RUN_NOW);
    /* reset the too-slow time keeper */
```

[↑ Back to docs](easy_c_docs.md)

### `Error`

```
  if(Curl_trc_init()) {
    DEBUGF(fprintf(stderr, "Error: Curl_trc_init failed\n"));
    goto fail;
```

[↑ Back to docs](easy_c_docs.md)

### `early`

```
  if(data->set.errorbuffer)
    /* clear this as early as possible */
    data->set.errorbuffer[0] = 0;
```

[↑ Back to docs](easy_c_docs.md)

### `easily`

```
 *
 * REALITY: it cannot just create and destroy the multi handle that easily. It
 * needs to keep it around since if this easy handle is used again b...
```

[↑ Back to docs](easy_c_docs.md)

### `easy`

```
#include "progress.h"
#include "easyif.h"
#include "multiif.h"
```

[↑ Back to docs](easy_c_docs.md)

### `easy_connection`

```

static CURLcode easy_connection(struct Curl_easy *data,
                                struct connectdata **connp)
```

[↑ Back to docs](easy_c_docs.md)

### `easy_events`

```

/* easy_events()
 *
```

[↑ Back to docs](easy_c_docs.md)

### `easy_init_flags`

```
static unsigned int  initialized;
static long          easy_init_flags;

```

[↑ Back to docs](easy_c_docs.md)

### `easy_lock`

```

#include "easy_lock.h"

```

[↑ Back to docs](easy_c_docs.md)

### `easy_perform`

```
/*
 * easy_perform() is the external interface that performs a blocking
 * transfer as previously setup.
```

[↑ Back to docs](easy_c_docs.md)

### `easy_transfer`

```

static CURLcode easy_transfer(struct Curl_multi *multi)
{
```

[↑ Back to docs](easy_c_docs.md)

### `easyif`

```
#include "progress.h"
#include "easyif.h"
#include "multiif.h"
```

[↑ Back to docs](easy_c_docs.md)

### `easyp`

```
          int act = poll2cselect(fds[i].revents); /* convert */
          infof(multi->easyp,
                "call curl_multi_socket_action(socket "
```

[↑ Back to docs](easy_c_docs.md)

### `effect`

```

  /* Set the new keepon state, so it takes effect no matter what error
   * may happen afterwards. */
```

[↑ Back to docs](easy_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](easy_c_docs.md)

### `elif`

```
#define system_strdup _strdup
#elif !defined(HAVE_STRDUP)
#define system_strdup Curl_strdup
```

[↑ Back to docs](easy_c_docs.md)

### `else`

```

#else

```

[↑ Back to docs](easy_c_docs.md)

### `enable`

```
  if(data->cookies && data->state.cookie_engine) {
    /* If cookies are enabled in the parent handle, we enable them
       in the clone as well! */
```

[↑ Back to docs](easy_c_docs.md)

### `enabled`

```
  if(data->cookies && data->state.cookie_engine) {
    /* If cookies are enabled in the parent handle, we enable them
       in the clone as well! */
```

[↑ Back to docs](easy_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](easy_c_docs.md)

### `engine`

```
 *
 * DEBUG: if 'events' is set TRUE, this function will use a replacement engine
 * instead of curl_multi_perform() and use curl_multi_socket_action(...
```

[↑ Back to docs](easy_c_docs.md)

### `enum`

```
  CURLcode result = CURLE_OK;
  enum dupstring i;
  enum dupblob j;
```

[↑ Back to docs](easy_c_docs.md)

### `error`

```

  /* Make sure to return some kind of error if there was a multi problem */
  if(mcode) {
```

[↑ Back to docs](easy_c_docs.md)

### `errorbuffer`

```

  if(data->set.errorbuffer)
    /* clear this as early as possible */
```

[↑ Back to docs](easy_c_docs.md)

### `errors`

```
    result = (mcode == CURLM_OUT_OF_MEMORY) ? CURLE_OUT_OF_MEMORY :
      /* The other multi errors should never happen, so return
         something ...
```

[↑ Back to docs](easy_c_docs.md)

### `event`

```

struct events {
  long ms;              /* timeout, run the timeout function when reached */
```

[↑ Back to docs](easy_c_docs.md)

### `events`

```

struct events {
  long ms;              /* timeout, run the timeout function when reached */
```

[↑ Back to docs](easy_c_docs.md)

### `events_setup`

```
/*
 * events_setup()
 *
```

[↑ Back to docs](easy_c_docs.md)

### `events_socket`

```

/* events_socket
 *
```

[↑ Back to docs](easy_c_docs.md)

### `events_timer`

```

/* events_timer
 *
```

[↑ Back to docs](easy_c_docs.md)

### `ever`

```
    result = (mcode == CURLM_OUT_OF_MEMORY) ? CURLE_OUT_OF_MEMORY :
      /* The other multi errors should never happen, so return
         something ...
```

[↑ Back to docs](easy_c_docs.md)

### `every`

```
  struct curltime now = Curl_now();
  /* Loop over every connection and make connection alive. */
  Curl_conncache_foreach(data,
```

[↑ Back to docs](easy_c_docs.md)

### `evs`

```
     returns and curl_multi_remove_handle() is called */
  static struct events evs = {2, FALSE, 0, NULL, 0};

```

[↑ Back to docs](easy_c_docs.md)

### `exactly`

```
 * given input easy handle. The returned handle will be a new working handle
 * with all options set exactly as the input source handle.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `exist`

```
#else /* DEBUGBUILD */
/* when not built with debug, this function does not exist */
#define easy_events(x) CURLE_NOT_BUILT_IN
```

[↑ Back to docs](easy_c_docs.md)

### `exit`

```
    /* this might have called a callback recursively which might have set this
       to false again on exit */
    Curl_set_in_callback(data, TRUE);
```

[↑ Back to docs](easy_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](easy_c_docs.md)

### `extension`

```
#if defined(_MSC_VER) && defined(_DLL)
#  pragma warning(disable:4232) /* MSVC extension, dllimport identity */
#endif
```

[↑ Back to docs](easy_c_docs.md)

### `external`

```
/*
 * curl_easy_init() is the external interface to alloc, setup and init an
 * easy handle that is returned. If anything goes wrong, NULL is returned...
```

[↑ Back to docs](easy_c_docs.md)


## F

### `FALSE`

```
  /* Call the actual init function, but without setting */
  result = global_init(flags, FALSE);

```

[↑ Back to docs](easy_c_docs.md)

### `FIRSTSOCKET`

```
  *n = 0;
  result = Curl_conn_recv(data, FIRSTSOCKET, buffer, buflen, &n1);

```

[↑ Back to docs](easy_c_docs.md)

### `Failed`

```
  if(sfd == CURL_SOCKET_BAD) {
    failf(data, "Failed to get recent socket");
    return CURLE_UNSUPPORTED_PROTOCOL;
```

[↑ Back to docs](easy_c_docs.md)

### `fail`

```
#include "cfilters.h"
#include "sendf.h" /* for failf function prototype */
#include "connect.h" /* for Curl_getconnectinfo */
```

[↑ Back to docs](easy_c_docs.md)

### `failed`

```
  if(Curl_trc_init()) {
    DEBUGF(fprintf(stderr, "Error: Curl_trc_init failed\n"));
    goto fail;
```

[↑ Back to docs](easy_c_docs.md)

### `failf`

```
#include "cfilters.h"
#include "sendf.h" /* for failf function prototype */
#include "connect.h" /* for Curl_getconnectinfo */
```

[↑ Back to docs](easy_c_docs.md)

### `failure`

```
  /* ignoring the return code is not nice, but atm we cannot really handle
     a failure here, room for future improvement! */
  (void)curl_multi_rem...
```

[↑ Back to docs](easy_c_docs.md)

### `false`

```
    /* this might have called a callback recursively which might have set this
       to false again on exit */
    Curl_set_in_callback(data, TRUE);
```

[↑ Back to docs](easy_c_docs.md)

### `far`

```

  /* We use curl_open() with undefined URL so far */
  result = Curl_open(&data);
```

[↑ Back to docs](easy_c_docs.md)

### `fds`

```
    struct pollfd *f;
    struct pollfd fds[4];
    int numfds = 0;
```

[↑ Back to docs](easy_c_docs.md)

### `features`

```
 * curl_global_init() globally initializes curl given a bitwise set of the
 * different features of what to initialize.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `few`

```
  /*
   * We setup a few buffers we need. We should probably make them
   * get setup on-demand in the code, as that would probably decrease
```

[↑ Back to docs](easy_c_docs.md)

### `figure`

```

    /* get the time stamp to use to figure out how long poll takes */
    before = Curl_now();
```

[↑ Back to docs](easy_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](easy_c_docs.md)

### `filter`

```
#include "select.h"
#include "cfilters.h"
#include "sendf.h" /* for failf function prototype */
```

[↑ Back to docs](easy_c_docs.md)

### `first`

```

  /* Copy src->set into dst->set first, then deal with the strings
     afterwards */
```

[↑ Back to docs](easy_c_docs.md)

### `fix`

```
    if(what == CURL_POLL_REMOVE) {
      /* this happens a bit too often, libcurl fix perhaps? */
      /* fprintf(stderr,
```

[↑ Back to docs](easy_c_docs.md)


## G

### `GLOBAL_INIT_IS_THREADSAFE`

```

#ifdef GLOBAL_INIT_IS_THREADSAFE

```

[↑ Back to docs](easy_c_docs.md)

### `GOOD_EASY_HANDLE`

```
{
  if(GOOD_EASY_HANDLE(data)) {
    SIGPIPE_VARIABLE(pipe_st);
```

[↑ Back to docs](easy_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](easy_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](easy_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](easy_c_docs.md)

### `HAVE_NET_IF_H`

```
#endif
#ifdef HAVE_NET_IF_H
#include <net/if.h>
```

[↑ Back to docs](easy_c_docs.md)

### `HAVE_STRDUP`

```
#define system_strdup _strdup
#elif !defined(HAVE_STRDUP)
#define system_strdup Curl_strdup
```

[↑ Back to docs](easy_c_docs.md)

### `HAVE_SYS_IOCTL_H`

```
#endif
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
```

[↑ Back to docs](easy_c_docs.md)

### `HAVE_SYS_PARAM_H`

```

#ifdef HAVE_SYS_PARAM_H
#include <sys/param.h>
```

[↑ Back to docs](easy_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](easy_c_docs.md)

### `Invalid`

```

  /* Invalid input, return immediately */
  if(!m || !f || !r || !s || !c)
```

[↑ Back to docs](easy_c_docs.md)


## K

### `KEEP_RECV_PAUSE`

```
  k = &data->req;
  oldstate = k->keepon & (KEEP_RECV_PAUSE| KEEP_SEND_PAUSE);

```

[↑ Back to docs](easy_c_docs.md)

### `KEEP_SEND_PAUSE`

```
  k = &data->req;
  oldstate = k->keepon & (KEEP_RECV_PAUSE| KEEP_SEND_PAUSE);

```

[↑ Back to docs](easy_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](easy_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](easy_c_docs.md)

### `Loop`

```
  struct curltime now = Curl_now();
  /* Loop over every connection and make connection alive. */
  Curl_conncache_foreach(data,
```

[↑ Back to docs](easy_c_docs.md)


## M

### `MAXCONNECTS`

```

  /* Copy the MAXCONNECTS option to the multi handle */
  curl_multi_setopt(multi, CURLMOPT_MAXCONNECTS, (long)data->set.maxconnects);
```

[↑ Back to docs](easy_c_docs.md)

### `MSTATE_PERFORMING`

```
  unpause_read = ((k->keepon & ~newstate & KEEP_SEND_PAUSE) &&
                  (data->mstate == MSTATE_PERFORMING ||
                   data->mstate...
```

[↑ Back to docs](easy_c_docs.md)

### `MSTATE_RATELIMITING`

```
                  (data->mstate == MSTATE_PERFORMING ||
                   data->mstate == MSTATE_RATELIMITING));
  /* Unpausing writes is detected on...
```

[↑ Back to docs](easy_c_docs.md)

### `MSVC`

```
#if defined(_MSC_VER) && defined(_DLL)
#  pragma warning(disable:4232) /* MSVC extension, dllimport identity */
#endif
```

[↑ Back to docs](easy_c_docs.md)

### `Make`

```

  /* Make sure we inited the global SSL stuff */
  global_init_lock();
```

[↑ Back to docs](easy_c_docs.md)


## N

### `NOTE`

```
 *
 * NOTE: if you have the receiving paused and you call this function to remove
 * the pausing, you may get your write callback called at this point...
```

[↑ Back to docs](easy_c_docs.md)

### `NULL`

```
 * curl_easy_init() is the external interface to alloc, setup and init an
 * easy handle that is returned. If anything goes wrong, NULL is returned.
 ...
```

[↑ Back to docs](easy_c_docs.md)


## O

### `OUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_c_docs.md)


## P

### `PGRS_HIDE`

```

  data->progress.flags |= PGRS_HIDE;
  data->state.current_speed = -1; /* init to negative == impossible */
```

[↑ Back to docs](easy_c_docs.md)

### `POLLERR`

```
    omask |= CURL_CSELECT_OUT;
  if(pollmask & POLLERR)
    omask |= CURL_CSELECT_ERR;
```

[↑ Back to docs](easy_c_docs.md)

### `POLLIN`

```
  int omask = 0;
  if(pollmask & POLLIN)
    omask |= CURL_CSELECT_IN;
```

[↑ Back to docs](easy_c_docs.md)

### `POLLOUT`

```
    omask |= CURL_CSELECT_IN;
  if(pollmask & POLLOUT)
    omask |= CURL_CSELECT_OUT;
```

[↑ Back to docs](easy_c_docs.md)

### `Performs`

```
/*
 * Performs connection upkeep for the given session handle.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `Progress`

```

  /* zero out Progress data: */
  memset(&data->progress, 0, sizeof(struct Progress));
```

[↑ Back to docs](easy_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](easy_c_docs.md)

### `PureInfo`

```

  /* zero out PureInfo data: */
  Curl_initinfo(data);
```

[↑ Back to docs](easy_c_docs.md)


## R

### `REALITY`

```
 *
 * REALITY: it cannot just create and destroy the multi handle that easily. It
 * needs to keep it around since if this easy handle is used again b...
```

[↑ Back to docs](easy_c_docs.md)

### `REMOVED`

```
        infof(easy, "socket cb: socket %" CURL_FORMAT_SOCKET_T
              " REMOVED", s);
      }
```

[↑ Back to docs](easy_c_docs.md)

### `Receives`

```
/*
 * Receives data from the connected socket. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](easy_c_docs.md)

### `Reinitialize`

```

  /* Reinitialize an SSL engine for the new handle
   * note: the engine name has already been copied by dupset */
```

[↑ Back to docs](easy_c_docs.md)

### `Returns`

```
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
 * Returns CURLE_OK on success, error code on error.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `Runs`

```
 *
 * Runs a transfer in a blocking manner using the events-based API
 */
```

[↑ Back to docs](easy_c_docs.md)


## S

### `SIGPIPE_VARIABLE`

```
  CURLcode result = CURLE_OK;
  SIGPIPE_VARIABLE(pipe_st);

```

[↑ Back to docs](easy_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](easy_c_docs.md)

### `SSL`

```
/*
 * curl_global_sslset() globally initializes the SSL backend to use.
 */
```

[↑ Back to docs](easy_c_docs.md)

### `STRING_ALTSVC`

```
      goto fail;
    if(outcurl->set.str[STRING_ALTSVC])
      (void)Curl_altsvc_load(outcurl->asi, outcurl->set.str[STRING_ALTSVC]);
```

[↑ Back to docs](easy_c_docs.md)

### `STRING_COPYPOSTFIELDS`

```
  /* duplicate memory areas pointed to */
  i = STRING_COPYPOSTFIELDS;
  if(src->set.str[i]) {
```

[↑ Back to docs](easy_c_docs.md)

### `STRING_DNS_INTERFACE`

```

    rc = Curl_set_dns_interface(outcurl, data->set.str[STRING_DNS_INTERFACE]);
    if(rc && rc != CURLE_NOT_BUILT_IN)
```

[↑ Back to docs](easy_c_docs.md)

### `STRING_DNS_LOCAL_IP4`

```

    rc = Curl_set_dns_local_ip4(outcurl, data->set.str[STRING_DNS_LOCAL_IP4]);
    if(rc && rc != CURLE_NOT_BUILT_IN)
```

[↑ Back to docs](easy_c_docs.md)

### `STRING_DNS_LOCAL_IP6`

```

    rc = Curl_set_dns_local_ip6(outcurl, data->set.str[STRING_DNS_LOCAL_IP6]);
    if(rc && rc != CURLE_NOT_BUILT_IN)
```

[↑ Back to docs](easy_c_docs.md)

### `STRING_DNS_SERVERS`

```

    rc = Curl_set_dns_servers(outcurl, data->set.str[STRING_DNS_SERVERS]);
    if(rc && rc != CURLE_NOT_BUILT_IN)
```

[↑ Back to docs](easy_c_docs.md)

### `STRING_HSTS`

```
      goto fail;
    if(outcurl->set.str[STRING_HSTS])
      (void)Curl_hsts_loadfile(outcurl,
```

[↑ Back to docs](easy_c_docs.md)

### `STRING_LAST`

```
     mid-function */
  memset(dst->set.str, 0, STRING_LAST * sizeof(char *));
  memset(dst->set.blobs, 0, BLOB_LAST * sizeof(struct curl_blob *));
```

[↑ Back to docs](easy_c_docs.md)

### `STRING_LASTZEROTERMINATED`

```
  /* duplicate all strings */
  for(i = (enum dupstring)0; i< STRING_LASTZEROTERMINATED; i++) {
    result = Curl_setstropt(&dst->set.str[i], src->set...
```

[↑ Back to docs](easy_c_docs.md)

### `STRING_SSL_ENGINE`

```
   * note: the engine name has already been copied by dupset */
  if(outcurl->set.str[STRING_SSL_ENGINE]) {
    if(Curl_ssl_set_engine(outcurl, outcur...
```

[↑ Back to docs](easy_c_docs.md)

### `Sends`

```
/*
 * Sends data over the connected socket.
 *
```

[↑ Back to docs](easy_c_docs.md)

### `Set`

```
  if(memoryfuncs) {
    /* Setup the default memory functions here (again) */
    Curl_cmalloc = (curl_malloc_callback)malloc;
```

[↑ Back to docs](easy_c_docs.md)

### `Setup`

```
  if(memoryfuncs) {
    /* Setup the default memory functions here (again) */
    Curl_cmalloc = (curl_malloc_callback)malloc;
```

[↑ Back to docs](easy_c_docs.md)

### `Simulate`

```
    data->state.keeps_speed.tv_sec = 0;
    /* Simulate socket events on next run for unpaused directions */
    if(!(newstate & KEEP_SEND_PAUSE))
```

[↑ Back to docs](easy_c_docs.md)

### `SingleRequest`

```
{
  struct SingleRequest *k;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](easy_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easy_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easy_c_docs.md)


## T

### `TIMEOUT`

```
      ev->ms = 0;
      /* fprintf(stderr, "call curl_multi_socket_action(TIMEOUT)\n"); */
      mcode = curl_multi_socket_action(multi, CURL_SOCKET_T...
```

[↑ Back to docs](easy_c_docs.md)

### `TRUE`

```

  result = global_init(flags, TRUE);

```

[↑ Back to docs](easy_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_c_docs.md)


## U

### `UNICODE`

```
curl_calloc_callback Curl_ccalloc = (curl_calloc_callback)calloc;
#if defined(_WIN32) && defined(UNICODE)
curl_wcsdup_callback Curl_cwcsdup = Curl_wcs...
```

[↑ Back to docs](easy_c_docs.md)

### `UPDATED`

```
        infof(easy, "socket cb: socket %" CURL_FORMAT_SOCKET_T
              " UPDATED as %s%s", s,
              (what&CURL_POLL_IN)?"IN":"",
```

[↑ Back to docs](easy_c_docs.md)

### `URL`

```

static curl_simple_lock s_lock = CURL_SIMPLE_LOCK_INIT;
#define global_init_lock() curl_simple_lock_lock(&s_lock)
```

[↑ Back to docs](easy_c_docs.md)

### `USE_ARES`

```

#ifdef USE_ARES
  {
```

[↑ Back to docs](easy_c_docs.md)

### `USE_WEBSOCKETS`

```

#ifdef USE_WEBSOCKETS
CURLcode Curl_connect_only_attach(struct Curl_easy *data)
```

[↑ Back to docs](easy_c_docs.md)

### `Unpausing`

```
                   data->mstate == MSTATE_RATELIMITING));
  /* Unpausing writes is detected on the next run in
   * transfer.c:Curl_readwrite(). This ...
```

[↑ Back to docs](easy_c_docs.md)

### `Use`

```

  /* zero out UserDefined data: */
  Curl_freeset(data);
```

[↑ Back to docs](easy_c_docs.md)

### `UserDefined`

```

  /* zero out UserDefined data: */
  Curl_freeset(data);
```

[↑ Back to docs](easy_c_docs.md)


## V

### `Verify`

```
{
  /* Verify that we got an easy handle we can work with. */
  if(!GOOD_EASY_HANDLE(data))
```

[↑ Back to docs](easy_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_c_docs.md)

### `Wrapper`

```
/*
 * Wrapper to call functions in Curl_conncache_foreach()
 *
```

[↑ Back to docs](easy_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_c_docs.md)


## _

### `_strdup`

```
#if defined(_WIN32_WCE)
#define system_strdup _strdup
#elif !defined(HAVE_STRDUP)
```

[↑ Back to docs](easy_c_docs.md)

### `_wcsdup`

```
#if defined(_WIN32) && defined(UNICODE)
curl_wcsdup_callback Curl_cwcsdup = Curl_wcsdup;
#endif
```

[↑ Back to docs](easy_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
