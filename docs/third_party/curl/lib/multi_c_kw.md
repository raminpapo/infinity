# Keywords Index: multi.c

**Source:** `third_party/curl/lib/multi.c`
**Total Keywords:** 500

---


## A

### `AFTER`

```

  /* We check the internal timeout *AFTER* we collected all sockets to
   * poll. Collecting the sockets may install new timers by protocols
```

[↑ Back to docs](multi_c_docs.md)

### `ALL`

```
  if(multi->in_callback)
    return CURLM_RECURSIVE_API_CALL;

```

[↑ Back to docs](multi_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multi_c_docs.md)

### `API`

```
  if(multi->in_callback)
    return CURLM_RECURSIVE_API_CALL;

```

[↑ Back to docs](multi_c_docs.md)

### `Aborted`

```
        result = CURLE_ABORTED_BY_CALLBACK;
        streamclose(data->conn, "Aborted by callback");

```

[↑ Back to docs](multi_c_docs.md)

### `Add`

```
 *
 * Called when a transfer is completed. Adds the given msg pointer to
 * the list kept in the multi handle.
```

[↑ Back to docs](multi_c_docs.md)

### `Adds`

```
 *
 * Called when a transfer is completed. Adds the given msg pointer to
 * the list kept in the multi handle.
```

[↑ Back to docs](multi_c_docs.md)

### `Asked`

```
  else {
    /* Asked to run due to time-out. Clear the 'lastcall' variable to force
       Curl_update_timer() to trigger a callback to the app again...
```

[↑ Back to docs](multi_c_docs.md)

### `Avoid`

```

    /* Avoid busy-looping when there is nothing particular to wait for */
    if(!curl_multi_timeout(multi, &sleep_ms) && sleep_ms) {
```

[↑ Back to docs](multi_c_docs.md)

### `a_few_on_stack`

```
  int retcode = 0;
  struct pollfd a_few_on_stack[NUM_POLLS_ON_STACK];
  struct curl_pollfds cpfds;
```

[↑ Back to docs](multi_c_docs.md)

### `aborted`

```
  case CURLE_WRITE_ERROR:
    /* When we are aborted due to a callback return code it basically have to
       be counted as premature as there is tro...
```

[↑ Back to docs](multi_c_docs.md)

### `about`

```
  /* This ignores the return code even in case of problems because there is
     nothing more to do about that, here */
  (void)singlesocket(multi, ea...
```

[↑ Back to docs](multi_c_docs.md)

### `above`

```
    /* stop using the multi handle's DNS cache, *after* the possible
       multi_done() call above */
    data->dns.hostcache = NULL;
```

[↑ Back to docs](multi_c_docs.md)

### `access`

```
  /* this function is usually called from another thread,
     it has to be careful only to access parts of the
     Curl_multi struct that are consta...
```

[↑ Back to docs](multi_c_docs.md)

### `accordingly`

```
 * and if we have a different state in any of those sockets from last time we
 * call the callback accordingly.
 */
```

[↑ Back to docs](multi_c_docs.md)

### `act`

```
    if(!data->multi->num_alive) {
      /* free the transfer buffer when we have no more active transfers */
      multi_xfer_bufs_free(data->multi);
```

[↑ Back to docs](multi_c_docs.md)

### `action`

```
  struct Curl_hash transfers; /* hash of transfers using this socket */
  unsigned int action;  /* what combined action READ/WRITE this socket waits
 ...
```

[↑ Back to docs](multi_c_docs.md)

### `actions`

```
     when only the curl_multi_socket() API is used. During that flow, only
     sockets that time-out or have actions will be dealt with. Since this
 ...
```

[↑ Back to docs](multi_c_docs.md)

### `active`

```
    if(!data->multi->num_alive) {
      /* free the transfer buffer when we have no more active transfers */
      multi_xfer_bufs_free(data->multi);
```

[↑ Back to docs](multi_c_docs.md)

### `activity`

```
#ifdef USE_WINSOCK
      /* Count up all our own sockets that had activity,
         and remove them from the event. */
```

[↑ Back to docs](multi_c_docs.md)

### `actual`

```
#ifdef USE_WINSOCK
/* Reset FD_WRITE for TCP sockets. Nothing is actually sent. UDP sockets cannot
 * be reset this way because an empty datagram woul...
```

[↑ Back to docs](multi_c_docs.md)

### `actually`

```
#ifdef USE_WINSOCK
/* Reset FD_WRITE for TCP sockets. Nothing is actually sent. UDP sockets cannot
 * be reset this way because an empty datagram woul...
```

[↑ Back to docs](multi_c_docs.md)

### `add`

```
                              struct Curl_easy *data);
static CURLMcode add_next_timeout(struct curltime now,
                                  struct...
```

[↑ Back to docs](multi_c_docs.md)

### `add_next_timeout`

```
                              struct Curl_easy *data);
static CURLMcode add_next_timeout(struct curltime now,
                                  struct...
```

[↑ Back to docs](multi_c_docs.md)

### `added`

```
/* multi->proto_hash destructor. Should never be called as elements
 * MUST be added with their own destructor */
static void ph_freeentry(void *p)
```

[↑ Back to docs](multi_c_docs.md)

### `adding`

```

  /* Prevent users from adding same easy handle more than once and prevent
     adding to more than one multi stack */
```

[↑ Back to docs](multi_c_docs.md)

### `additional`

```
       * loop iteration. We only check this on the last iteration to ensure
       * that if we know we have additional work to do immediately
       ...
```

[↑ Back to docs](multi_c_docs.md)

### `advance`

```
        if(control) {
          /* if positive, advance to DO_DONE
             if negative, go back to DOING */
```

[↑ Back to docs](multi_c_docs.md)

### `after`

```
                           CURLcode status,  /* an error if this is called
                                                after an error was detected...
```

[↑ Back to docs](multi_c_docs.md)

### `again`

```
         closed and the application thus needs to be told, even if it
         is likely that the same socket(s) will again be used further
         d...
```

[↑ Back to docs](multi_c_docs.md)

### `agreement`

```
  /* Will always be FALSE. Cannot use a 0 assert here since compilers
   * are not in agreement if they then want a NORETURN attribute or
   * not. *s...
```

[↑ Back to docs](multi_c_docs.md)

### `ahead`

```
    /* When we are aborted due to a callback return code it basically have to
       be counted as premature as there is trouble ahead if we do not. W...
```

[↑ Back to docs](multi_c_docs.md)

### `alive`

```
  if(state == MSTATE_COMPLETED) {
    /* changing to COMPLETED means there is one less easy handle 'alive' */
    DEBUGASSERT(data->multi->num_alive >...
```

[↑ Back to docs](multi_c_docs.md)

### `all`

```

/* function pointer called once when switching TO a state */
typedef void (*init_multistate_func)(struct Curl_easy *data);
```

[↑ Back to docs](multi_c_docs.md)

### `allocate`

```
    if(!data->multi->xfer_buf) {
      failf(data, "could not allocate xfer_buf of %zu bytes",
            (size_t)data->set.buffer_size);
```

[↑ Back to docs](multi_c_docs.md)

### `allow`

```
  /*
   * No failure allowed in this function beyond this point. No modification of
   * easy nor multi handle allowed before this except for potentia...
```

[↑ Back to docs](multi_c_docs.md)

### `allowed`

```
  /*
   * No failure allowed in this function beyond this point. No modification of
   * easy nor multi handle allowed before this except for potentia...
```

[↑ Back to docs](multi_c_docs.md)

### `allows`

```
   When there is a change for connection limits like max host connections etc,
   this likely only allows one new transfer. When there is a pipewait c...
```

[↑ Back to docs](multi_c_docs.md)

### `almost`

```
       * (i.e. CURLM_CALL_MULTI_PERFORM == TRUE) then we should do that before
       * declaring the connection timed out as we may almost have a com...
```

[↑ Back to docs](multi_c_docs.md)


## B

### `BAD`

```
{
  if(s != CURL_SOCKET_BAD) {
    /* only look for proper sockets */
```

[↑ Back to docs](multi_c_docs.md)

### `BUNDLE_`

```
void Curl_multiuse_state(struct Curl_easy *data,
                         int bundlestate) /* use BUNDLE_* defines */
{
```

[↑ Back to docs](multi_c_docs.md)

### `Better`

```

       Better close the connection here, at once.
    */
```

[↑ Back to docs](multi_c_docs.md)


## C

### `COMPLETED`

```
  "DONE",
  "COMPLETED",
  "MSGSENT",
```

[↑ Back to docs](multi_c_docs.md)

### `CONNCACHE_LOCK`

```

  CONNCACHE_LOCK(data);
  /* The closure handle only ever has default timeouts set. To improve the
```

[↑ Back to docs](multi_c_docs.md)

### `CONNCACHE_UNLOCK`

```
    data->state.conn_cache->next_easy_id = 0;
  CONNCACHE_UNLOCK(data);

```

[↑ Back to docs](multi_c_docs.md)

### `CONNECT`

```

#ifndef CURL_CONNECTION_HASH_SIZE
#define CURL_CONNECTION_HASH_SIZE 97
```

[↑ Back to docs](multi_c_docs.md)

### `CONNECTING`

```
  "RESOLVING",
  "CONNECTING",
  "TUNNELING",
```

[↑ Back to docs](multi_c_docs.md)

### `CONNECT_ONLY`

```
    /* This removes a handle that was part the multi interface that used
       CONNECT_ONLY, that connection is now left alive but since this handle
...
```

[↑ Back to docs](multi_c_docs.md)

### `CONNECT_PEND`

```
 *
 * Returns TRUE/FALSE whether the state is changed to trigger a CONNECT_PEND
 * => CONNECT action.
```

[↑ Back to docs](multi_c_docs.md)

### `CONN_INUSE`

```
  Curl_detach_connection(data);
  if(CONN_INUSE(conn)) {
    /* Stop if still used. */
```

[↑ Back to docs](multi_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multi_c_docs.md)

### `CURL`

```
/*
  CURL_SOCKET_HASH_TABLE_SIZE should be a prime number. Increasing it from 97
  to 911 takes on a 32-bit machine 4 x 804 = 3211 more bytes. Still, ...
```

[↑ Back to docs](multi_c_docs.md)

### `CURLEASY_MAGIC_NUMBER`

```
        DEBUGASSERT(data);
        DEBUGASSERT(data->magic == CURLEASY_MAGIC_NUMBER);

```

[↑ Back to docs](multi_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
  switch(status) {
  case CURLE_ABORTED_BY_CALLBACK:
  case CURLE_READ_ERROR:
```

[↑ Back to docs](multi_c_docs.md)

### `CURLE_AGAIN`

```
    failf(data, "attempt to borrow xfer_buf when already borrowed");
    return CURLE_AGAIN;
  }
```

[↑ Back to docs](multi_c_docs.md)

### `CURLE_FAILED_INIT`

```
    failf(data, "transfer has no multi handle");
    return CURLE_FAILED_INIT;
  }
```

[↑ Back to docs](multi_c_docs.md)

### `CURLE_GOT_NOTHING`

```
          (void)multi_done(data, CURLE_OK, FALSE);
          /* multi_done() might return CURLE_GOT_NOTHING */
          result = Curl_follow(data, ne...
```

[↑ Back to docs](multi_c_docs.md)

### `CURLE_HTTP2_STREAM`

```
        if(!(data->conn->handler->flags & PROTOPT_DUAL) &&
           result != CURLE_HTTP2_STREAM)
          streamclose(data->conn, "Transfer return...
```

[↑ Back to docs](multi_c_docs.md)

### `CURLE_NO_CONNECTION_AVAILABLE`

```
      result = Curl_connect(data, &async, &connected);
      if(CURLE_NO_CONNECTION_AVAILABLE == result) {
        /* There was no connection availabl...
```

[↑ Back to docs](multi_c_docs.md)

### `CURLE_OK`

```
    /* Stop if multi_done() has already been called */
    return CURLE_OK;

```

[↑ Back to docs](multi_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
    }
    *result = CURLE_OPERATION_TIMEDOUT;
    if(data->conn) {
```

[↑ Back to docs](multi_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
            (size_t)data->set.buffer_size);
      return CURLE_OUT_OF_MEMORY;
    }
```

[↑ Back to docs](multi_c_docs.md)

### `CURLE_READ_ERROR`

```
  case CURLE_ABORTED_BY_CALLBACK:
  case CURLE_READ_ERROR:
  case CURLE_WRITE_ERROR:
```

[↑ Back to docs](multi_c_docs.md)

### `CURLE_RECV_ERROR`

```

      if(data->req.done || (result == CURLE_RECV_ERROR)) {
        /* If CURLE_RECV_ERROR happens early enough, we assume it was a race
```

[↑ Back to docs](multi_c_docs.md)

### `CURLE_SEND_ERROR`

```
        }
        else if((CURLE_SEND_ERROR == result) &&
                data->conn->bits.reuse) {
```

[↑ Back to docs](multi_c_docs.md)

### `CURLE_WRITE_ERROR`

```
  case CURLE_READ_ERROR:
  case CURLE_WRITE_ERROR:
    /* When we are aborted due to a callback return code it basically have to
```

[↑ Back to docs](multi_c_docs.md)

### `CURLM`

```
                                    struct Curl_easy *data);
static CURLMcode singlesocket(struct Curl_multi *multi,
                              str...
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMOPT_CHUNK_LENGTH_PENALTY_SIZE`

```
    break;
  case CURLMOPT_CHUNK_LENGTH_PENALTY_SIZE:
    break;
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMOPT_CONTENT_LENGTH_PENALTY_SIZE`

```
    break;
  case CURLMOPT_CONTENT_LENGTH_PENALTY_SIZE:
    break;
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMOPT_MAXCONNECTS`

```
    break;
  case CURLMOPT_MAXCONNECTS:
    uarg = va_arg(param, unsigned long);
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMOPT_MAX_CONCURRENT_STREAMS`

```
    break;
  case CURLMOPT_MAX_CONCURRENT_STREAMS:
    {
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMOPT_MAX_HOST_CONNECTIONS`

```
    break;
  case CURLMOPT_MAX_HOST_CONNECTIONS:
    multi->max_host_connections = va_arg(param, long);
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMOPT_MAX_PIPELINE_LENGTH`

```
    /* options formerly used for pipelining */
  case CURLMOPT_MAX_PIPELINE_LENGTH:
    break;
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMOPT_MAX_TOTAL_CONNECTIONS`

```
    break;
  case CURLMOPT_MAX_TOTAL_CONNECTIONS:
    multi->max_total_connections = va_arg(param, long);
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMOPT_PIPELINING`

```
    break;
  case CURLMOPT_PIPELINING:
    multi->multiplexing = va_arg(param, long) & CURLPIPE_MULTIPLEX ? 1 : 0;
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMOPT_PIPELINING_SERVER_BL`

```
    break;
  case CURLMOPT_PIPELINING_SERVER_BL:
    break;
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMOPT_PIPELINING_SITE_BL`

```
    break;
  case CURLMOPT_PIPELINING_SITE_BL:
    break;
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMOPT_PUSHDATA`

```
    break;
  case CURLMOPT_PUSHDATA:
    multi->push_userp = va_arg(param, void *);
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMOPT_PUSHFUNCTION`

```
    break;
  case CURLMOPT_PUSHFUNCTION:
    multi->push_cb = va_arg(param, curl_push_callback);
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMOPT_SOCKETDATA`

```
    break;
  case CURLMOPT_SOCKETDATA:
    multi->socket_userp = va_arg(param, void *);
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMOPT_SOCKETFUNCTION`

```
  switch(option) {
  case CURLMOPT_SOCKETFUNCTION:
    multi->socket_cb = va_arg(param, curl_socket_callback);
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMOPT_TIMERDATA`

```
    break;
  case CURLMOPT_TIMERDATA:
    multi->timer_userp = va_arg(param, void *);
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMOPT_TIMERFUNCTION`

```
    break;
  case CURLMOPT_TIMERFUNCTION:
    multi->timer_cb = va_arg(param, curl_multi_timer_callback);
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMSG_DONE`

```

        msg->extmsg.msg = CURLMSG_DONE;
        msg->extmsg.easy_handle = data;
```

[↑ Back to docs](multi_c_docs.md)

### `CURLM_ABORTED_BY_CALLBACK`

```
    if(multi->num_alive)
      return CURLM_ABORTED_BY_CALLBACK;
    multi->dead = FALSE;
```

[↑ Back to docs](multi_c_docs.md)

### `CURLM_ADDED_ALREADY`

```
  if(data->multi)
    return CURLM_ADDED_ALREADY;

```

[↑ Back to docs](multi_c_docs.md)

### `CURLM_BAD_EASY_HANDLE`

```
  if(!GOOD_EASY_HANDLE(data))
    return CURLM_BAD_EASY_HANDLE;

```

[↑ Back to docs](multi_c_docs.md)

### `CURLM_BAD_FUNCTION_ARGUMENT`

```
  if(!ufds)
    return CURLM_BAD_FUNCTION_ARGUMENT;

```

[↑ Back to docs](multi_c_docs.md)

### `CURLM_BAD_HANDLE`

```
  if(!GOOD_MULTI_HANDLE(multi))
    return CURLM_BAD_HANDLE;

```

[↑ Back to docs](multi_c_docs.md)

### `CURLM_BAD_SOCKET`

```
  if(!there)
    return CURLM_BAD_SOCKET;

```

[↑ Back to docs](multi_c_docs.md)

### `CURLM_CALL_MULTI_PERFORM`

```
             WAITDO or DO! */
          rc = CURLM_CALL_MULTI_PERFORM;

```

[↑ Back to docs](multi_c_docs.md)

### `CURLM_INTERNAL_ERROR`

```
      if(!data->conn)
        return CURLM_INTERNAL_ERROR;
    }
```

[↑ Back to docs](multi_c_docs.md)

### `CURLM_OK`

```

  return CURLM_OK;
}
```

[↑ Back to docs](multi_c_docs.md)

### `CURLM_OUT_OF_MEMORY`

```
    if(Curl_waitfds_add_ps(&cwfds, &ps)) {
      result = CURLM_OUT_OF_MEMORY;
      goto out;
```

[↑ Back to docs](multi_c_docs.md)

### `CURLM_RECURSIVE_API_CALL`

```
  if(multi->in_callback)
    return CURLM_RECURSIVE_API_CALL;

```

[↑ Back to docs](multi_c_docs.md)

### `CURLM_UNKNOWN_OPTION`

```
  default:
    res = CURLM_UNKNOWN_OPTION;
    break;
```

[↑ Back to docs](multi_c_docs.md)

### `CURLM_UNRECOVERABLE_POLL`

```
    if(pollrc < 0) {
      result = CURLM_UNRECOVERABLE_POLL;
      goto out;
```

[↑ Back to docs](multi_c_docs.md)

### `CURLM_WAKEUP_FAILURE`

```
        if(!return_success)
          return CURLM_WAKEUP_FAILURE;
      }
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMcode`

```
                                    struct Curl_easy *data);
static CURLMcode singlesocket(struct Curl_multi *multi,
                              str...
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMoption`

```
CURLMcode curl_multi_setopt(struct Curl_multi *multi,
                            CURLMoption option, ...)
{
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMsg`

```

CURLMsg *curl_multi_info_read(struct Curl_multi *multi, int *msgs_in_queue)
{
```

[↑ Back to docs](multi_c_docs.md)

### `CURLMstate`

```
/* always use this function to change state, to make debugging easier */
static void mstate(struct Curl_easy *data, CURLMstate state
#ifdef DEBUGBUILD
```

[↑ Back to docs](multi_c_docs.md)

### `CURLPIPE_MULTIPLEX`

```
  case CURLMOPT_PIPELINING:
    multi->multiplexing = va_arg(param, long) & CURLPIPE_MULTIPLEX ? 1 : 0;
    break;
```

[↑ Back to docs](multi_c_docs.md)

### `CURLRES_ASYNCH`

```
      if(dns) {
#ifdef CURLRES_ASYNCH
        data->state.async.dns = dns;
```

[↑ Back to docs](multi_c_docs.md)

### `CURLWC_DONE`

```
              struct WildcardData *wc = data->wildcard;
              if(wc->state == CURLWC_DONE || wc->state == CURLWC_SKIP) {
                /* sk...
```

[↑ Back to docs](multi_c_docs.md)

### `CURLWC_SKIP`

```
              struct WildcardData *wc = data->wildcard;
              if(wc->state == CURLWC_DONE || wc->state == CURLWC_SKIP) {
                /* sk...
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_CONNECTION_HASH_SIZE`

```

#ifndef CURL_CONNECTION_HASH_SIZE
#define CURL_CONNECTION_HASH_SIZE 97
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_DISABLE_FTP`

```
          if(!dophase_done) {
#ifndef CURL_DISABLE_FTP
            /* some steps needed for wildcard matching */
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#ifndef CURL_DISABLE_HTTP
    case MSTATE_TUNNELING:
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_DISABLE_PROXY`

```
    const char *host =
#ifndef CURL_DISABLE_PROXY
      conn->bits.socksproxy ?
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#if defined(DEBUGBUILD) && defined(CURL_DISABLE_VERBOSE_STRINGS)
  (void) lineno;
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_DNS_HASH_SIZE`

```

#ifndef CURL_DNS_HASH_SIZE
#define CURL_DNS_HASH_SIZE 71
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
    DEBUGF(infof(data, "multi_done, not reusing connection=%"
                       CURL_FORMAT_CURL_OFF_T ", forbid=%d"
                       ", cl...
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_FORMAT_TIMEDIFF_T`

```
    if(data->mstate == MSTATE_RESOLVING)
      failf(data, "Resolving timed out after %" CURL_FORMAT_TIMEDIFF_T
            " milliseconds", Curl_time...
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_HTTP_VERSION_1_1`

```
          streamclose(data->conn, "Disconnect HTTP/2 for HTTP/1");
          data->state.httpwant = CURL_HTTP_VERSION_1_1;
          /* clear the erro...
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_LOCK_DATA_CONNECT`

```
  /* Point to the shared or multi handle connection cache */
  if(data->share && (data->share->specifier & (1<< CURL_LOCK_DATA_CONNECT)))
    data->st...
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_LOCK_DATA_PSL`

```
  /* Do the same for PSL. */
  if(data->share && (data->share->specifier & (1 << CURL_LOCK_DATA_PSL)))
    data->psl = &data->share->psl;
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_MULTI_HANDLE`

```

#define CURL_MULTI_HANDLE 0x000bab1e

```

[↑ Back to docs](multi_c_docs.md)

### `CURL_POLL_IN`

```
        continue;
      if(ps.actions[i] & CURL_POLL_IN)
        FD_SET(ps.sockets[i], read_fd_set);
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_POLL_OUT`

```
        FD_SET(ps.sockets[i], read_fd_set);
      if(ps.actions[i] & CURL_POLL_OUT)
        FD_SET(ps.sockets[i], write_fd_set);
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_POLL_REMOVE`

```
          set_in_callback(multi, TRUE);
          rc = multi->socket_cb(data, s, CURL_POLL_REMOVE,
                                multi->socket_userp...
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_PREREQFUNC_OK`

```
        Curl_set_in_callback(data, false);
        if(prereq_rc != CURL_PREREQFUNC_OK) {
          failf(data, "operation aborted by pre-request callb...
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_SOCKET_BAD`

```
{
  if(s != CURL_SOCKET_BAD) {
    /* only look for proper sockets */
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_SOCKET_HASH_TABLE_SIZE`

```
/*
  CURL_SOCKET_HASH_TABLE_SIZE should be a prime number. Increasing it from 97
  to 911 takes on a 32-bit machine 4 x 804 = 3211 more bytes. Still, ...
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_SOCKET_TIMEOUT`

```
  }
  if(s != CURL_SOCKET_TIMEOUT) {
    struct Curl_sh_entry *entry = sh_getentry(&multi->sockhash, s);
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_WAIT_POLLIN`

```
    unsigned short events = 0;
    if(extra_fds[i].events & CURL_WAIT_POLLIN)
      events |= POLLIN;
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_WAIT_POLLOUT`

```
      events |= POLLPRI;
    if(extra_fds[i].events & CURL_WAIT_POLLOUT)
      events |= POLLOUT;
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_WAIT_POLLPRI`

```
      events |= POLLIN;
    if(extra_fds[i].events & CURL_WAIT_POLLPRI)
      events |= POLLPRI;
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_WANT_RECV`

```
    unsigned sockindex = 0;
    if(CURL_WANT_RECV(data)) {
      DEBUGASSERT(conn->sockfd != CURL_SOCKET_BAD);
```

[↑ Back to docs](multi_c_docs.md)

### `CURL_WANT_SEND`

```

    if(CURL_WANT_SEND(data)) {
      if((conn->sockfd != conn->writesockfd) ||
```

[↑ Back to docs](multi_c_docs.md)

### `CURLcode`

```

static CURLcode multi_done(struct Curl_easy *data,
                           CURLcode status,  /* an error if this is called
```

[↑ Back to docs](multi_c_docs.md)

### `Call`

```
 *
 * Called when a transfer is completed. Adds the given msg pointer to
 * the list kept in the multi handle.
```

[↑ Back to docs](multi_c_docs.md)

### `Called`

```
 *
 * Called when a transfer is completed. Adds the given msg pointer to
 * the list kept in the multi handle.
```

[↑ Back to docs](multi_c_docs.md)

### `Cannot`

```
  (void)p;
  /* Will always be FALSE. Cannot use a 0 assert here since compilers
   * are not in agreement if they then want a NORETURN attribute or
```

[↑ Back to docs](multi_c_docs.md)

### `Check`

```
/*
 * Check whether a timeout occurred, and handle it if it did
 */
```

[↑ Back to docs](multi_c_docs.md)

### `Cleanup`

```

  /* Cleanup possible redirect junk */
  Curl_safefree(data->req.newurl);
```

[↑ Back to docs](multi_c_docs.md)

### `Clear`

```

      /* Clear the pointer to the connection cache */
      data->state.conn_cache = NULL;
```

[↑ Back to docs](multi_c_docs.md)

### `Close`

```

    /* Close all the connections in the connection cache */
    Curl_conncache_multi_close_all(multi);
```

[↑ Back to docs](multi_c_docs.md)

### `Collecting`

```
  /* We check the internal timeout *AFTER* we collected all sockets to
   * poll. Collecting the sockets may install new timers by protocols
   * and ...
```

[↑ Back to docs](multi_c_docs.md)

### `Compare`

```
    /* This means that the struct is added as a node in the splay tree.
       Compare if the new time is earlier, and only remove-old/add-new if it
 ...
```

[↑ Back to docs](multi_c_docs.md)

### `Connect`

```
    CONNCACHE_UNLOCK(data);
    DEBUGF(infof(data, "Connection still in use %zu, "
                 "no more multi_done now!",
```

[↑ Back to docs](multi_c_docs.md)

### `Connection`

```
    CONNCACHE_UNLOCK(data);
    DEBUGF(infof(data, "Connection still in use %zu, "
                 "no more multi_done now!",
```

[↑ Back to docs](multi_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multi_c_docs.md)

### `Count`

```
#ifdef USE_WINSOCK
      /* Count up all our own sockets that had activity,
         and remove them from the event. */
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_attach_connection`

```
/*
 * Curl_attach_connection() attaches this transfer to this connection.
 *
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conn_adjust_pollset`

```
    Curl_pollset_add_socks(data, ps, connecting_getsock);
    Curl_conn_adjust_pollset(data, ps);
    break;
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conn_connect`

```
      DEBUGASSERT(data->conn);
      result = Curl_conn_connect(data, FIRSTSOCKET, FALSE, &connected);
      if(connected && !result) {
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conn_ev_data_attach`

```
    conn->handler->attach(data, conn);
  Curl_conn_ev_data_attach(conn, data);
}
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conn_ev_data_detach`

```
  if(conn) {
    Curl_conn_ev_data_detach(conn, data);
    Curl_llist_remove(&conn->easyq, &data->conn_queue, NULL);
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conn_ev_data_done`

```
  /* Inform connection filters that this transfer is done */
  Curl_conn_ev_data_done(data, premature);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conn_get_socket`

```
    return GETSOCK_BLANK;
  sockfd = Curl_conn_get_socket(data, FIRSTSOCKET);
  if(sockfd != CURL_SOCKET_BAD) {
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conn_is_connected`

```

  if(Curl_conn_is_connected(conn, FIRSTSOCKET)
     && conn->bits.protoconnstart) {
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conn_is_ip_connected`

```
     !(data->req.keepon & (KEEP_RECV_PAUSE|KEEP_SEND_PAUSE)) &&
     Curl_conn_is_ip_connected(data, FIRSTSOCKET)) {
    infof(data, "WARNING: no sock...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conn_is_multiplex`

```
     ) || conn->bits.close
       || (premature && !Curl_conn_is_multiplex(conn, FIRSTSOCKET))) {
    DEBUGF(infof(data, "multi_done, not reusing conn...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conncache_add_pollfds`

```

  if(Curl_conncache_add_pollfds(&multi->conn_cache, &cpfds)) {
    result = CURLM_OUT_OF_MEMORY;
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conncache_add_waitfds`

```

  if(Curl_conncache_add_waitfds(&multi->conn_cache, &cwfds)) {
    result = CURLM_OUT_OF_MEMORY;
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conncache_destroy`

```
  Curl_hash_destroy(&multi->hostcache);
  Curl_conncache_destroy(&multi->conn_cache);
  free(multi);
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conncache_foreach`

```
    /* Mark any connect-only connection for closure */
    Curl_conncache_foreach(data, data->state.conn_cache,
                           NULL, close...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conncache_init`

```

  if(Curl_conncache_init(&multi->conn_cache, multi, chashsize))
    goto error;
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conncache_multi_close_all`

```
    /* Close all the connections in the connection cache */
    Curl_conncache_multi_close_all(multi);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conncache_multi_perform`

```
  sigpipe_apply(multi->conn_cache.closure_handle, &pipe_st);
  Curl_conncache_multi_perform(multi);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conncache_multi_socket`

```
       * by the multi's conncache. */
      Curl_conncache_multi_socket(multi, s, ev_bitmask);
    }
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conncache_remove_conn`

```
    connclose(conn, "disconnecting");
    Curl_conncache_remove_conn(data, conn, FALSE);
    CONNCACHE_UNLOCK(data);
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_conncache_return_conn`

```
    CONNCACHE_UNLOCK(data);
    if(Curl_conncache_return_conn(data, conn)) {
      /* remember the most recently used connection */
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_connect`

```
         can be entered from SETUP and from PENDING. */
      result = Curl_connect(data, &async, &connected);
      if(CURLE_NO_CONNECTION_AVAILABLE ...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_cwriter_is_paused`

```
      }
      else if(data->req.done && !Curl_cwriter_is_paused(data)) {

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_detach_connection`

```
     that could be freed anytime */
  Curl_detach_connection(data);
  Curl_expire_clear(data); /* stop all timers */
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_disconnect`

```
    CONNCACHE_UNLOCK(data);
    Curl_disconnect(data, conn, premature);
  }
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_dns_entry`

```
    {
      struct Curl_dns_entry *dns = NULL;
      struct connectdata *conn = data->conn;
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_easy`

```
static void move_pending_to_connect(struct Curl_multi *multi,
                                    struct Curl_easy *data);
static CURLMcode singlesock...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_expire`

```
  Curl_detach_connection(data);
  Curl_expire_clear(data); /* stop all timers */
}
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_expire_clear`

```
  Curl_detach_connection(data);
  Curl_expire_clear(data); /* stop all timers */
}
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_expire_done`

```
/*
 * Curl_expire_done()
 *
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_fetch_addr`

```
      /* check if we have the name resolved by now */
      dns = Curl_fetch_addr(data, hostname, conn->primary.remote_port);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_follow`

```
              follow = FOLLOW_RETRY;
              drc = Curl_follow(data, newurl, follow);
              if(!drc) {
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_getconnectinfo`

```
    curl_socket_t s;
    s = Curl_getconnectinfo(data, &c);
    if((s != CURL_SOCKET_BAD) && c) {
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_h2_http_1_1_error`

```
      else if((CURLE_HTTP2_STREAM == result) &&
              Curl_h2_http_1_1_error(data)) {
        CURLcode ret = Curl_retry_request(data, &newurl)...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_hash`

```
struct Curl_sh_entry {
  struct Curl_hash transfers; /* hash of transfers using this socket */
  unsigned int action;  /* what combined action READ/WR...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_hash_add`

```
  /* make/add new hash entry */
  if(!Curl_hash_add(sh, (char *)&s, sizeof(curl_socket_t), check)) {
    Curl_hash_destroy(&check->transfers);
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_hash_delete`

```
     sh_freeentry(). */
  Curl_hash_delete(sh, (char *)&s, sizeof(curl_socket_t));
}
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_hash_destroy`

```
    struct Curl_sh_entry *sh = (struct Curl_sh_entry *)he->ptr;
    Curl_hash_destroy(&sh->transfers);
    he = Curl_hash_next_element(&iter);
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_hash_element`

```
  struct Curl_hash_iterator iter;
  struct Curl_hash_element *he;

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_hash_init`

```

  Curl_hash_init(&check->transfers, TRHASH_SIZE, trhash, trhash_compare,
                 trhash_dtor);
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_hash_iterator`

```
{
  struct Curl_hash_iterator iter;
  struct Curl_hash_element *he;
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_hash_next_element`

```
  Curl_hash_start_iterate(h, &iter);
  he = Curl_hash_next_element(&iter);
  while(he) {
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_hash_pick`

```
    /* only look for proper sockets */
    return Curl_hash_pick(sh, (char *)&s, sizeof(curl_socket_t));
  }
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_hash_print`

```
 *
 * Curl_hash_print(&multi->sockhash, debug_print_sock_hash);
 *
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_hash_start_iterate`

```
  DEBUGASSERT(h);
  Curl_hash_start_iterate(h, &iter);
  he = Curl_hash_next_element(&iter);
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_hash_str`

```
  Curl_hash_init(&multi->proto_hash, 23,
                 Curl_hash_str, Curl_str_key_compare, ph_freeentry);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_hostcache_clean`

```
        /* clear out the usage of the shared DNS cache */
        Curl_hostcache_clean(data, data->dns.hostcache);
        data->dns.hostcache = NULL;
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_hostcache_prune`

```
  }
  Curl_hostcache_prune(data);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_http_connect`

```
      DEBUGASSERT(data->conn);
      result = Curl_http_connect(data, &protocol_connected);
#ifndef CURL_DISABLE_PROXY
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_init_CONNECT`

```
    NULL,              /* SETUP */
    Curl_init_CONNECT, /* CONNECT */
    NULL,              /* RESOLVING */
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_init_dnscache`

```

  Curl_init_dnscache(&multi->hostcache, dnssize);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_init_do`

```
       connection, only this transfer */
    Curl_init_do(data, NULL);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_is_in_callback`

```

bool Curl_is_in_callback(struct Curl_easy *data)
{
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_llist`

```
{
  Curl_llist_append(&multi->msglist, msg, &msg->list);
}
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_llist_append`

```
{
  Curl_llist_append(&multi->msglist, msg, &msg->list);
}
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_llist_count`

```
     !multi->in_callback &&
     Curl_llist_count(&multi->msglist)) {
    /* there is one or more messages in the list */
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_llist_element`

```
  bool premature;
  struct Curl_llist_element *e;
  CURLMcode rc;
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_llist_init`

```

  Curl_llist_init(&multi->msglist, NULL);
  Curl_llist_init(&multi->pending, NULL);
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_llist_insert_next`

```

  Curl_llist_insert_next(timeoutlist, prev, node, &node->list);
  return CURLM_OK;
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_llist_remove`

```
    if(data->mstate == MSTATE_PENDING)
      Curl_llist_remove(&multi->pending, &data->connect_queue, NULL);
    else
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_message`

```
 */
static void multi_addmsg(struct Curl_multi *multi, struct Curl_message *msg)
{
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_multi`

```

static void move_pending_to_connect(struct Curl_multi *multi,
                                    struct Curl_easy *data);
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_multi_add_perform`

```

CURLMcode Curl_multi_add_perform(struct Curl_multi *multi,
                                 struct Curl_easy *data,
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_multi_closed`

```
    /* if this is NULL here, the socket has been closed and notified so
       already by Curl_multi_closed() */
    if(entry) {
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_multi_connchanged`

```
/*
 * Curl_multi_connchanged() is called to tell that there is a connection in
 * this multi handle that has changed state (multiplexing become possib...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_multi_handle`

```

struct Curl_multi *Curl_multi_handle(size_t hashsize, /* socket hash */
                                     size_t chashsize, /* connection hash */
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_multi_max_concurrent_streams`

```

unsigned int Curl_multi_max_concurrent_streams(struct Curl_multi *multi)
{
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_multi_max_host_connections`

```

size_t Curl_multi_max_host_connections(struct Curl_multi *multi)
{
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_multi_max_total_connections`

```

size_t Curl_multi_max_total_connections(struct Curl_multi *multi)
{
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_multi_pollset_ev`

```
  multi_getsock(data, &cur_poll);
  mresult = Curl_multi_pollset_ev(multi, data, &cur_poll, &data->last_poll);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_multi_xfer_buf_borrow`

```

CURLcode Curl_multi_xfer_buf_borrow(struct Curl_easy *data,
                                    char **pbuf, size_t *pbuflen)
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_multi_xfer_buf_release`

```

void Curl_multi_xfer_buf_release(struct Curl_easy *data, char *buf)
{
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_multi_xfer_ulbuf_borrow`

```

CURLcode Curl_multi_xfer_ulbuf_borrow(struct Curl_easy *data,
                                      char **pbuf, size_t *pbuflen)
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_multi_xfer_ulbuf_release`

```

void Curl_multi_xfer_ulbuf_release(struct Curl_easy *data, char *buf)
{
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_multiplex_wanted`

```
/* Return TRUE if the application asked for multiplexing */
bool Curl_multiplex_wanted(const struct Curl_multi *multi)
{
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_multiuse_state`

```

void Curl_multiuse_state(struct Curl_easy *data,
                         int bundlestate) /* use BUNDLE_* defines */
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_nop_stmt`

```
#else
#define multi_warn_debug(x,y) Curl_nop_stmt
#endif
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_now`

```
  struct Curl_tree *t;
  struct curltime now = Curl_now();
  SIGPIPE_VARIABLE(pipe_st);
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_once_resolved`

```
           to the WAITCONNECT state */
        result = Curl_once_resolved(data, &connected);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_pgrsDone`

```
       another callback */
    int rc = Curl_pgrsDone(data);
    if(!result && rc)
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_pgrsLimitWaitTime`

```
          send_timeout_ms =
            Curl_pgrsLimitWaitTime(data->progress.uploaded,
                                   data->progress.ul_limit_siz...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_pgrsTime`

```
  data->req.chunk = FALSE;
  Curl_pgrsTime(data, TIMER_PRETRANSFER);
}
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_pgrsUpdate`

```
      /* if both rates are within spec, resume transfer */
      if(Curl_pgrsUpdate(data))
        result = CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_pgrsUpdate_nometer`

```
          multi_posttransfer(data);
          Curl_pgrsUpdate_nometer(data);
        }
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_poll`

```
  */
  Curl_pollset_reset(data, ps);
  if(!data->conn)
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_pollfds_add_ps`

```
    multi_getsock(data, &ps);
    if(Curl_pollfds_add_ps(&cpfds, &ps)) {
      result = CURLM_OUT_OF_MEMORY;
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_pollfds_add_sock`

```
      events |= POLLOUT;
    if(Curl_pollfds_add_sock(&cpfds, extra_fds[i].fd, events)) {
      result = CURLM_OUT_OF_MEMORY;
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_pollfds_cleanup`

```
out:
  Curl_pollfds_cleanup(&cpfds);
  return result;
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_pollfds_init`

```

  Curl_pollfds_init(&cpfds, a_few_on_stack, NUM_POLLS_ON_STACK);
  memset(&ps, 0, sizeof(ps));
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_pollset_add_socks`

```
  case MSTATE_RESOLVING:
    Curl_pollset_add_socks(data, ps, Curl_resolv_getsock);
    /* connection filters are not involved in this phase. It's ok ...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_pollset_reset`

```
  */
  Curl_pollset_reset(data, ps);
  if(!data->conn)
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_pretransfer`

```
         back to this state. */
      result = Curl_pretransfer(data);
      if(result)
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_psl_destroy`

```
    Curl_hash_destroy(&multi->hostcache);
    Curl_psl_destroy(&multi->psl);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_ratelimit`

```
          multistate(data, MSTATE_PERFORMING);
          Curl_ratelimit(data, *nowp);
        }
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_readwrite`

```
      /* read/write data if it is ready to do so */
      result = Curl_readwrite(data);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_req_done`

```
  if(!result)
    result = Curl_req_done(&data->req, data, premature);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_resolv_check`

```
      if(!dns)
        result = Curl_resolv_check(data, &dns);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_resolv_getsock`

```
  case MSTATE_RESOLVING:
    Curl_pollset_add_socks(data, ps, Curl_resolv_getsock);
    /* connection filters are not involved in this phase. It's ok ...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_resolv_unlock`

```
  if(conn->dns_entry) {
    Curl_resolv_unlock(data, conn->dns_entry); /* done with this */
    conn->dns_entry = NULL;
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_resolver_kill`

```
  /* Stop the resolver and free its own resources (but not dns_entry yet). */
  Curl_resolver_kill(data);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_retry_request`

```

          drc = Curl_retry_request(data, &newurl);
          if(drc) {
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_safefree`

```
  /* Cleanup possible redirect junk */
  Curl_safefree(data->req.newurl);
  Curl_safefree(data->req.location);
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_set_in_callback`

```
        /* call the prerequest callback function */
        Curl_set_in_callback(data, true);
        prereq_rc = data->set.fprereq(data->set.prereq_u...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_sh_entry`

```

struct Curl_sh_entry {
  struct Curl_hash transfers; /* hash of transfers using this socket */
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_speedcheck`

```
      else
        result = Curl_speedcheck(data, *nowp);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_splay`

```
  do {
    multi->timetree = Curl_splaygetbest(now, multi->timetree, &t);
    if(t) {
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_splaycomparekeys`

```

    if(Curl_splaycomparekeys(multi->timetree->key, now) > 0) {
      /* some time left before expiration */
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_splaygetbest`

```
  do {
    multi->timetree = Curl_splaygetbest(now, multi->timetree, &t);
    if(t) {
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_splayinsert`

```
       case we need to recompute future timers. */
    multi->timetree = Curl_splayinsert(*tv, multi->timetree,
                                      ...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_splayremove`

```
       the splay tree first and then re-add the new value */
    rc = Curl_splayremove(multi->timetree, &data->state.timenode,
                       ...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_str_key_compare`

```
  Curl_hash_init(&multi->proto_hash, 23,
                 Curl_hash_str, Curl_str_key_compare, ph_freeentry);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_timediff`

```
      failf(data, "Resolving timed out after %" CURL_FORMAT_TIMEDIFF_T
            " milliseconds", Curl_timediff(*now, since));
    else if(data->mst...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_timediff_ceil`

```
      /* some time left before expiration */
      timediff_t diff = Curl_timediff_ceil(multi->timetree->key, now);
      /* this should be safe even ...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_timediff_us`

```
    node = (struct time_node *)e->ptr;
    diff = Curl_timediff_us(node->time, now);
    if(diff <= 0)
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_timeleft`

```
{
  timediff_t timeout_ms = Curl_timeleft(data, now, connect_timeout);
  if(timeout_ms < 0) {
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_tree`

```
  CURLMcode returncode = CURLM_OK;
  struct Curl_tree *t;
  struct curltime now = Curl_now();
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_update_timer`

```

  /* A somewhat crude work-around for a little glitch in Curl_update_timer()
     that happens if the lastcall time is set to the same time when the ...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_updatesocket`

```

CURLcode Curl_updatesocket(struct Curl_easy *data)
{
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_wait_ms`

```
        sleep_ms = timeout_ms;
      Curl_wait_ms(sleep_ms);
    }
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_waitfds_add_ps`

```
    multi_getsock(data, &ps);
    if(Curl_waitfds_add_ps(&cwfds, &ps)) {
      result = CURLM_OUT_OF_MEMORY;
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_waitfds_init`

```

  Curl_waitfds_init(&cwfds, ufds, size);
  memset(&ps, 0, sizeof(ps));
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_wildcard_dtor`

```

  Curl_wildcard_dtor(&data->wildcard);

```

[↑ Back to docs](multi_c_docs.md)

### `Curl_xfer_is_blocked`

```
      }
      else if(data->state.select_bits && !Curl_xfer_is_blocked(data)) {
        /* This avoids CURLM_CALL_MULTI_PERFORM so that a very fast tr...
```

[↑ Back to docs](multi_c_docs.md)

### `Curl_xfer_write_done`

```
  /* Make sure that transfer client writes are really done now. */
  r2 = Curl_xfer_write_done(data, premature);
  if(r2 && !result)
```

[↑ Back to docs](multi_c_docs.md)


## D

### `DEBUGASSERT`

```
  (((x) && (x)->magic == CURL_MULTI_HANDLE)? TRUE: \
  (DEBUGASSERT(!(x)), FALSE))
#else
```

[↑ Back to docs](multi_c_docs.md)

### `DEBUGBUILD`

```

#ifdef DEBUGBUILD
/* On a debug build, we want to fail hard on multi handles that
```

[↑ Back to docs](multi_c_docs.md)

### `DEBUGF`

```
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  DEBUGF(infof(data, "multi_done[%s]: status: %d prem: %d done: %d",
               ...
```

[↑ Back to docs](multi_c_docs.md)

### `DID`

```
  "DOING_MORE",
  "DID",
  "PERFORMING",
```

[↑ Back to docs](multi_c_docs.md)

### `DNS`

```

#ifndef CURL_DNS_HASH_SIZE
#define CURL_DNS_HASH_SIZE 71
```

[↑ Back to docs](multi_c_docs.md)

### `DOING`

```
  "DO",
  "DOING",
  "DOING_MORE",
```

[↑ Back to docs](multi_c_docs.md)

### `DOING_MORE`

```
  "DOING",
  "DOING_MORE",
  "DID",
```

[↑ Back to docs](multi_c_docs.md)

### `DONE`

```
  "RATELIMITING",
  "DONE",
  "COMPLETED",
```

[↑ Back to docs](multi_c_docs.md)

### `DO_DONE`

```

          /* after DO, go DO_DONE... or DO_MORE */
          else if(data->conn->bits.do_more) {
```

[↑ Back to docs](multi_c_docs.md)

### `DO_MORE`

```
/*
 * multi_do_more() is called during the DO_MORE multi state. It is basically a
 * second stage DO state which (wrongly) was introduced to support F...
```

[↑ Back to docs](multi_c_docs.md)

### `DWORD`

```
    else { /* now wait... if not ready during the pre-check (pollrc == 0) */
      WSAWaitForMultipleEvents(1, &multi->wsa_event, FALSE, (DWORD)timeou...
```

[↑ Back to docs](multi_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multi_c_docs.md)

### `Debug`

```
#if 0
/* Debug-function, used like this:
 *
```

[↑ Back to docs](multi_c_docs.md)

### `Decrease`

```
      unsigned char oldactions = last_ps->actions[i];
      /* this socket has been removed. Decrease user count */
      entry->users--;
```

[↑ Back to docs](multi_c_docs.md)

### `Default`

```
  if(sockfd != CURL_SOCKET_BAD) {
    /* Default is to wait to something from the server */
    socks[0] = sockfd;
```

[↑ Back to docs](multi_c_docs.md)

### `Detect`

```
  /* We have 0 .. N sockets already and we get to know about the 0 .. M
     sockets we should have from now on. Detect the differences, remove no
   ...
```

[↑ Back to docs](multi_c_docs.md)

### `Disconnect`

```
      if(data->mstate > MSTATE_DO) {
        streamclose(data->conn, "Disconnect due to timeout");
        *stream_error = TRUE;
```

[↑ Back to docs](multi_c_docs.md)

### `Downgrades`

```
        if(!ret) {
          infof(data, "Downgrades to HTTP/1.1");
          streamclose(data->conn, "Disconnect HTTP/2 for HTTP/1");
```

[↑ Back to docs](multi_c_docs.md)

### `During`

```
     be taken care of even when this handle is added in the midst of operation
     when only the curl_multi_socket() API is used. During that flow, o...
```

[↑ Back to docs](multi_c_docs.md)


## E

### `EAGAIN`

```
               data from it until it receives an error (except EINTR).
               In normal cases it will get EAGAIN or EWOULDBLOCK
              ...
```

[↑ Back to docs](multi_c_docs.md)

### `EINTR`

```
            /* the reading socket is non-blocking, try to read
               data from it until it receives an error (except EINTR).
               I...
```

[↑ Back to docs](multi_c_docs.md)

### `ENABLE_WAKEUP`

```
#else
#ifdef ENABLE_WAKEUP
  if(wakeup_create(multi->wakeup_pair, TRUE) < 0) {
```

[↑ Back to docs](multi_c_docs.md)

### `EWOULDBLOCK`

```
               data from it until it receives an error (except EINTR).
               In normal cases it will get EAGAIN or EWOULDBLOCK
              ...
```

[↑ Back to docs](multi_c_docs.md)

### `EXPIRE_CONNECTTIMEOUT`

```
           in SETUP before we enter CONNECT the first time. */
        Curl_expire(data, data->set.connecttimeout, EXPIRE_CONNECTTIMEOUT);

```

[↑ Back to docs](multi_c_docs.md)

### `EXPIRE_LAST`

```

  DEBUGASSERT(id < EXPIRE_LAST);

```

[↑ Back to docs](multi_c_docs.md)

### `EXPIRE_RUN_NOW`

```
     happen. */
  Curl_expire(data, 0, EXPIRE_RUN_NOW);

```

[↑ Back to docs](multi_c_docs.md)

### `EXPIRE_TIMEOUT`

```
      if(data->set.timeout)
        Curl_expire(data, data->set.timeout, EXPIRE_TIMEOUT);
      if(data->set.connecttimeout)
```

[↑ Back to docs](multi_c_docs.md)

### `EXPIRE_TOOFAST`

```
        else if(send_timeout_ms >= recv_timeout_ms)
          Curl_expire(data, send_timeout_ms, EXPIRE_TOOFAST);
        else
```

[↑ Back to docs](multi_c_docs.md)

### `Each`

```
 *
 * Each Curl_easy has a list of timeouts. The add_next_timeout() is called
 * when it has just been removed from the splay tree because the timeout...
```

[↑ Back to docs](multi_c_docs.md)

### `Enable`

```
 *
 * Enable the hash print function first by editing hash.c
 */
```

[↑ Back to docs](multi_c_docs.md)

### `Expire`

```
 *
 * Expire replaces a former timeout using the same id if already set.
 */
```

[↑ Back to docs](multi_c_docs.md)


## F

### `FALLTHROUGH`

```
    premature = TRUE;
    FALLTHROUGH();
  default:
```

[↑ Back to docs](multi_c_docs.md)

### `FALSE`

```
  (((x) && (x)->magic == CURL_MULTI_HANDLE)? TRUE: \
  (DEBUGASSERT(!(x)), FALSE))
#else
```

[↑ Back to docs](multi_c_docs.md)

### `FDSET_SOCK`

```
    for(i = 0; i < ps.num; i++) {
      if(!FDSET_SOCK(ps.sockets[i]))
        /* pretend it does not exist */
```

[↑ Back to docs](multi_c_docs.md)

### `FD_ACCEPT`

```
    if(cpfds.pfds[i].events & POLLIN)
      mask |= FD_READ|FD_ACCEPT|FD_CLOSE;
    if(cpfds.pfds[i].events & POLLPRI)
```

[↑ Back to docs](multi_c_docs.md)

### `FD_CLOSE`

```
    if(cpfds.pfds[i].events & POLLIN)
      mask |= FD_READ|FD_ACCEPT|FD_CLOSE;
    if(cpfds.pfds[i].events & POLLPRI)
```

[↑ Back to docs](multi_c_docs.md)

### `FD_CONNECT`

```
    if(cpfds.pfds[i].events & POLLOUT) {
      mask |= FD_WRITE|FD_CONNECT|FD_CLOSE;
      reset_socket_fdwrite(cpfds.pfds[i].fd);
```

[↑ Back to docs](multi_c_docs.md)

### `FD_OOB`

```
    if(cpfds.pfds[i].events & POLLPRI)
      mask |= FD_OOB;
    if(cpfds.pfds[i].events & POLLOUT) {
```

[↑ Back to docs](multi_c_docs.md)

### `FD_READ`

```
    if(cpfds.pfds[i].events & POLLIN)
      mask |= FD_READ|FD_ACCEPT|FD_CLOSE;
    if(cpfds.pfds[i].events & POLLPRI)
```

[↑ Back to docs](multi_c_docs.md)

### `FD_SET`

```
      if(ps.actions[i] & CURL_POLL_IN)
        FD_SET(ps.sockets[i], read_fd_set);
      if(ps.actions[i] & CURL_POLL_OUT)
```

[↑ Back to docs](multi_c_docs.md)

### `FD_WRITE`

```
#ifdef USE_WINSOCK
/* Reset FD_WRITE for TCP sockets. Nothing is actually sent. UDP sockets cannot
 * be reset this way because an empty datagram woul...
```

[↑ Back to docs](multi_c_docs.md)

### `FIRSTSOCKET`

```
     ) || conn->bits.close
       || (premature && !Curl_conn_is_multiplex(conn, FIRSTSOCKET))) {
    DEBUGF(infof(data, "multi_done, not reusing conn...
```

[↑ Back to docs](multi_c_docs.md)

### `FOLLOW_FAKE`

```
            data->req.location = NULL;
            result = Curl_follow(data, newurl, FOLLOW_FAKE);
            if(result) {
```

[↑ Back to docs](multi_c_docs.md)

### `FOLLOW_NONE`

```
          char *newurl = NULL;
          followtype follow = FOLLOW_NONE;
          CURLcode drc;
```

[↑ Back to docs](multi_c_docs.md)

### `FOLLOW_REDIR`

```
            data->req.newurl = NULL;
            follow = FOLLOW_REDIR;
          }
```

[↑ Back to docs](multi_c_docs.md)

### `FOLLOW_RETRY`

```
            if(!drc || (drc == CURLE_SEND_ERROR)) {
              follow = FOLLOW_RETRY;
              drc = Curl_follow(data, newurl, follow);
```

[↑ Back to docs](multi_c_docs.md)

### `FTP`

```
 * multi_do_more() is called during the DO_MORE multi state. It is basically a
 * second stage DO state which (wrongly) was introduced to support FTP'...
```

[↑ Back to docs](multi_c_docs.md)

### `Fill`

```

  /* Fill in the 'current' struct with the state as it is now: what sockets to
     supervise and for what actions */
```

[↑ Back to docs](multi_c_docs.md)

### `First`

```
  CURLMcode rc;
  /* First, make some basic checks that the CURLM handle is a good handle */
  if(!GOOD_MULTI_HANDLE(multi))
```

[↑ Back to docs](multi_c_docs.md)

### `Follow`

```
              else {
                /* Follow failed */
                result = drc;
```

[↑ Back to docs](multi_c_docs.md)

### `Force`

```
    if(data->conn) {
      /* Force connection closed if the connection has indeed been used */
      if(data->mstate > MSTATE_DO) {
```

[↑ Back to docs](multi_c_docs.md)


## G

### `GETSOCK_BLANK`

```
  if(!conn)
    return GETSOCK_BLANK;
  sockfd = Curl_conn_get_socket(data, FIRSTSOCKET);
```

[↑ Back to docs](multi_c_docs.md)

### `GETSOCK_READSOCK`

```
    socks[0] = sockfd;
    return GETSOCK_READSOCK(0);
  }
```

[↑ Back to docs](multi_c_docs.md)

### `GETSOCK_WRITESOCK`

```
    socks[0] = conn->sockfd;
    return GETSOCK_WRITESOCK(0);
  }
```

[↑ Back to docs](multi_c_docs.md)

### `GOOD_EASY_HANDLE`

```
  /* Verify that we got a somewhat good easy handle too */
  if(!GOOD_EASY_HANDLE(data))
    return CURLM_BAD_EASY_HANDLE;
```

[↑ Back to docs](multi_c_docs.md)

### `GOOD_MULTI_HANDLE`

```
 * us early warning on things only discovered by valgrind otherwise. */
#define GOOD_MULTI_HANDLE(x) \
  (((x) && (x)->magic == CURL_MULTI_HANDLE)? TR...
```

[↑ Back to docs](multi_c_docs.md)

### `GSS_AUTHRECV`

```
#if defined(USE_SPNEGO)
      && !(conn->http_negotiate_state == GSS_AUTHRECV ||
           conn->proxy_negotiate_state == GSS_AUTHRECV)
```

[↑ Back to docs](multi_c_docs.md)


## H

### `HAVE_MSG_NOSIGNAL`

```
{
#if defined(HAVE_SIGNAL) && defined(SIGPIPE) && !defined(HAVE_MSG_NOSIGNAL)
  /* restore the signal handler for SIGPIPE before we get back */
```

[↑ Back to docs](multi_c_docs.md)

### `HAVE_SIGNAL`

```
{
#if defined(HAVE_SIGNAL) && defined(SIGPIPE) && !defined(HAVE_MSG_NOSIGNAL)
  /* restore the signal handler for SIGPIPE before we get back */
```

[↑ Back to docs](multi_c_docs.md)

### `HCACHE_MULTI`

```
    data->dns.hostcache = &multi->hostcache;
    data->dns.hostcachetype = HCACHE_MULTI;
  }
```

[↑ Back to docs](multi_c_docs.md)

### `HCACHE_NONE`

```
  if(!data->dns.hostcache ||
     (data->dns.hostcachetype == HCACHE_NONE)) {
    data->dns.hostcache = &multi->hostcache;
```

[↑ Back to docs](multi_c_docs.md)

### `HTTP`

```
    /* A "stream" here is a logical stream if the protocol can handle that
       (HTTP/2), or the full connection for older protocols */
    bool str...
```

[↑ Back to docs](multi_c_docs.md)

### `HTTP_1_1_REQUIRED`

```
          if(!newurl)
            /* typically for HTTP_1_1_REQUIRED error on first flight */
            newurl = strdup(data->state.url);
```

[↑ Back to docs](multi_c_docs.md)

### `Handle`

```
  if(timeout_ms < 0) {
    /* Handle timed out */
    struct curltime since;
```

[↑ Back to docs](multi_c_docs.md)

### `Have`

```
          else {
            /* Have error handler disconnect conn if we cannot retry */
            stream_error = TRUE;
```

[↑ Back to docs](multi_c_docs.md)

### `Having`

```
      /* Only perform the transfer if there is a good socket to work with.
         Having both BAD is a signal to skip immediately to DONE */
      i...
```

[↑ Back to docs](multi_c_docs.md)

### `Hostname`

```
        result = CURLE_OK;
        infof(data, "Hostname '%s' was found in DNS cache", hostname);
      }
```

[↑ Back to docs](multi_c_docs.md)


## I

### `INIT`

```
static const char * const multi_statename[]={
  "INIT",
  "PENDING",
```

[↑ Back to docs](multi_c_docs.md)

### `INT_MAX`

```
    uarg = va_arg(param, unsigned long);
    if(uarg <= UINT_MAX)
      multi->maxconnects = (unsigned int)uarg;
```

[↑ Back to docs](multi_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](multi_c_docs.md)

### `Important`

```

  /* Important: reset the conn pointer so that we do not point to memory
     that could be freed anytime */
```

[↑ Back to docs](multi_c_docs.md)

### `Increasing`

```
/*
  CURL_SOCKET_HASH_TABLE_SIZE should be a prime number. Increasing it from 97
  to 911 takes on a 32-bit machine 4 x 804 = 3211 more bytes. Still, ...
```

[↑ Back to docs](multi_c_docs.md)

### `Indicate`

```

  /* Indicate that we are in the splay tree and insert the new timer expiry
     value since it is our local minimum. */
```

[↑ Back to docs](multi_c_docs.md)

### `Inform`

```

  /* Inform connection filters that this transfer is done */
  Curl_conn_ev_data_done(data, premature);
```

[↑ Back to docs](multi_c_docs.md)

### `Initialize`

```

  /* Initialize timeout list for this handle */
  Curl_llist_init(&data->state.timeoutlist, NULL);
```

[↑ Back to docs](multi_c_docs.md)

### `Initializes`

```

/* Initializes `poll_set` with the current socket poll actions needed
 * for transfer `data`. */
```

[↑ Back to docs](multi_c_docs.md)

### `Insert`

```

    /* Insert this node again into the splay. Keep the timer in the list in
       case we need to recompute future timers. */
```

[↑ Back to docs](multi_c_docs.md)

### `Internal`

```
    if(rc)
      infof(data, "Internal error removing splay node = %d", rc);
  }
```

[↑ Back to docs](multi_c_docs.md)

### `Its`

```
 * "Some tests at 7000 and 9000 connections showed that the socket hash lookup
 * is somewhat of a bottle neck. Its current implementation may be a bi...
```

[↑ Back to docs](multi_c_docs.md)


## K

### `KEEP_RECV`

```
  if(expect_sockets && !ps->num &&
     !(data->req.keepon & (KEEP_RECV_PAUSE|KEEP_SEND_PAUSE)) &&
     Curl_conn_is_ip_connected(data, FIRSTSOCKET)) ...
```

[↑ Back to docs](multi_c_docs.md)

### `KEEP_RECV_PAUSE`

```
  if(expect_sockets && !ps->num &&
     !(data->req.keepon & (KEEP_RECV_PAUSE|KEEP_SEND_PAUSE)) &&
     Curl_conn_is_ip_connected(data, FIRSTSOCKET)) ...
```

[↑ Back to docs](multi_c_docs.md)

### `KEEP_SEND_PAUSE`

```
  if(expect_sockets && !ps->num &&
     !(data->req.keepon & (KEEP_RECV_PAUSE|KEEP_SEND_PAUSE)) &&
     Curl_conn_is_ip_connected(data, FIRSTSOCKET)) ...
```

[↑ Back to docs](multi_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](multi_c_docs.md)

### `Keep`

```

    /* Insert this node again into the splay. Keep the timer in the list in
       case we need to recompute future timers. */
```

[↑ Back to docs](multi_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](multi_c_docs.md)


## M

### `MAGIC`

```
/* On a debug build, we want to fail hard on multi handles that
 * are not NULL, but no longer have the MAGIC touch. This gives
 * us early warning on...
```

[↑ Back to docs](multi_c_docs.md)

### `MORE`

```
  "DOING",
  "DOING_MORE",
  "DID",
```

[↑ Back to docs](multi_c_docs.md)

### `MSGSENT`

```
  "COMPLETED",
  "MSGSENT",
};
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_COMPLETED`

```
  if(data->mstate >= MSTATE_PENDING &&
     data->mstate < MSTATE_COMPLETED) {
    infof(data,
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_CONNECT`

```
  case MSTATE_SETUP:
  case MSTATE_CONNECT:
    /* nothing to poll for yet */
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_CONNECTING`

```

  case MSTATE_CONNECTING:
  case MSTATE_TUNNELING:
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_DID`

```

  case MSTATE_DID: /* same as PERFORMING in regard to polling */
  case MSTATE_PERFORMING:
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_DO`

```
  if(data->conn &&
     data->mstate > MSTATE_DO &&
     data->mstate < MSTATE_COMPLETED) {
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_DOING`

```
  case MSTATE_DO:
  case MSTATE_DOING:
    Curl_pollset_add_socks(data, ps, doing_getsock);
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_DOING_MORE`

```

  case MSTATE_DOING_MORE:
    Curl_pollset_add_socks(data, ps, domore_getsock);
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_DONE`

```

  case MSTATE_DONE:
  case MSTATE_COMPLETED:
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_INIT`

```
  /* set the easy handle */
  multistate(data, MSTATE_INIT);

```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_LAST`

```
  CURLMstate oldstate = data->mstate;
  static const init_multistate_func finit[MSTATE_LAST] = {
    NULL,              /* INIT */
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_MSGSENT`

```
  return ((data->mstate != MSTATE_PENDING) &&
          (data->mstate != MSTATE_MSGSENT));
}
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_PENDING`

```
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  if(data->mstate >= MSTATE_PENDING &&
     data->mstate < MSTATE_COMPLETED) {
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_PERFORMING`

```
  case MSTATE_DID: /* same as PERFORMING in regard to polling */
  case MSTATE_PERFORMING:
    Curl_pollset_add_socks(data, ps, perform_getsock);
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_PROTOCONNECT`

```

  case MSTATE_PROTOCONNECT:
  case MSTATE_PROTOCONNECTING:
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_PROTOCONNECTING`

```
  case MSTATE_PROTOCONNECT:
  case MSTATE_PROTOCONNECTING:
    Curl_pollset_add_socks(data, ps, protocol_getsock);
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_RATELIMITING`

```

  case MSTATE_RATELIMITING:
    /* we need to let time pass, ignore socket(s) */
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_RESOLVING`

```

  case MSTATE_RESOLVING:
    Curl_pollset_add_socks(data, ps, Curl_resolv_getsock);
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_SETUP`

```
  case MSTATE_PENDING:
  case MSTATE_SETUP:
  case MSTATE_CONNECT:
```

[↑ Back to docs](multi_c_docs.md)

### `MSTATE_TUNNELING`

```
  case MSTATE_CONNECTING:
  case MSTATE_TUNNELING:
    Curl_pollset_add_socks(data, ps, connecting_getsock);
```

[↑ Back to docs](multi_c_docs.md)

### `MUST`

```
/* multi->proto_hash destructor. Should never be called as elements
 * MUST be added with their own destructor */
static void ph_freeentry(void *p)
```

[↑ Back to docs](multi_c_docs.md)

### `Make`

```

  /* Make sure that transfer client writes are really done now. */
  r2 = Curl_xfer_write_done(data, premature);
```

[↑ Back to docs](multi_c_docs.md)

### `Mark`

```
  if(data->state.lastconnect_id != -1) {
    /* Mark any connect-only connection for closure */
    Curl_conncache_foreach(data, data->state.conn_cach...
```

[↑ Back to docs](multi_c_docs.md)

### `Marks`

```
 *
 * Removes the expire timer. Marks it as done.
 *
```

[↑ Back to docs](multi_c_docs.md)


## N

### `NEGOTIATE`

```
     forced us to close this connection. This is ignored for requests taking
     place in a NTLM/NEGOTIATE authentication handshake

```

[↑ Back to docs](multi_c_docs.md)

### `NORETURN`

```
  /* Will always be FALSE. Cannot use a 0 assert here since compilers
   * are not in agreement if they then want a NORETURN attribute or
   * not. *s...
```

[↑ Back to docs](multi_c_docs.md)

### `NOT`

```

  /* NOTE NOTE NOTE
     We do not touch the easy handle here! */
```

[↑ Back to docs](multi_c_docs.md)

### `NOTE`

```

  /* NOTE NOTE NOTE
     We do not touch the easy handle here! */
```

[↑ Back to docs](multi_c_docs.md)

### `NO_SIGNAL`

```
    /* Do the loop and only alter the signal ignore state if the next handle
       has a different NO_SIGNAL state than the previous */
    do {
```

[↑ Back to docs](multi_c_docs.md)

### `NTLM`

```
     forced us to close this connection. This is ignored for requests taking
     place in a NTLM/NEGOTIATE authentication handshake

```

[↑ Back to docs](multi_c_docs.md)

### `NTLMSTATE_TYPE2`

```
#if defined(USE_NTLM)
      && !(conn->http_ntlm_state == NTLMSTATE_TYPE2 ||
           conn->proxy_ntlm_state == NTLMSTATE_TYPE2)
```

[↑ Back to docs](multi_c_docs.md)

### `NULL`

```
/* On a debug build, we want to fail hard on multi handles that
 * are not NULL, but no longer have the MAGIC touch. This gives
 * us early warning on...
```

[↑ Back to docs](multi_c_docs.md)

### `NUM_POLLS_ON_STACK`

```

#define NUM_POLLS_ON_STACK 10

```

[↑ Back to docs](multi_c_docs.md)

### `Need`

```
  /* Check for last_poll.sockets that no longer appear in ps->sockets.
   * Need to remove the easy handle from the multi->sockhash->transfers and
   ...
```

[↑ Back to docs](multi_c_docs.md)

### `Note`

```

       Note that this ignores the return code simply because there is
       nothing really useful to do with it anyway! */
```

[↑ Back to docs](multi_c_docs.md)

### `Nothing`

```
#ifdef USE_WINSOCK
/* Reset FD_WRITE for TCP sockets. Nothing is actually sent. UDP sockets cannot
 * be reset this way because an empty datagram woul...
```

[↑ Back to docs](multi_c_docs.md)

### `Now`

```

      /* Now we fall-through and do the timer-based stuff, since we do not want
         to force the user to have to deal with timeouts as long as a...
```

[↑ Back to docs](multi_c_docs.md)


## O

### `Only`

```

      /* Only perform the transfer if there is a good socket to work with.
         Having both BAD is a signal to skip immediately to DONE */
```

[↑ Back to docs](multi_c_docs.md)

### `Operation`

```
      if(k->size != -1) {
        failf(data, "Operation timed out after %" CURL_FORMAT_TIMEDIFF_T
              " milliseconds with %" CURL_FORMAT_CU...
```

[↑ Back to docs](multi_c_docs.md)


## P

### `PENDING`

```
  "INIT",
  "PENDING",
  "SETUP",
```

[↑ Back to docs](multi_c_docs.md)

### `PERFORMING`

```
  "DID",
  "PERFORMING",
  "RATELIMITING",
```

[↑ Back to docs](multi_c_docs.md)

### `POLLIN`

```
    unsigned short events = 0;
    if(extra_fds[i].events & CURL_WAIT_POLLIN)
      events |= POLLIN;
```

[↑ Back to docs](multi_c_docs.md)

### `POLLOUT`

```
      events |= POLLPRI;
    if(extra_fds[i].events & CURL_WAIT_POLLOUT)
      events |= POLLOUT;
```

[↑ Back to docs](multi_c_docs.md)

### `POLLPRI`

```
      events |= POLLIN;
    if(extra_fds[i].events & CURL_WAIT_POLLPRI)
      events |= POLLPRI;
```

[↑ Back to docs](multi_c_docs.md)

### `PROTOCONNECT`

```
  "TUNNELING",
  "PROTOCONNECT",
  "PROTOCONNECTING",
```

[↑ Back to docs](multi_c_docs.md)

### `PROTOCONNECTING`

```
  "PROTOCONNECT",
  "PROTOCONNECTING",
  "DO",
```

[↑ Back to docs](multi_c_docs.md)

### `PROTOPT_DIRLOCK`

```
        else {
          if(data->conn && !(data->conn->handler->flags & PROTOPT_DIRLOCK))
            /* set socket event bitmask if they are not loc...
```

[↑ Back to docs](multi_c_docs.md)

### `PROTOPT_DUAL`

```
      if(result) {
        if(!(data->conn->handler->flags & PROTOPT_DUAL) &&
           result != CURLE_HTTP2_STREAM)
```

[↑ Back to docs](multi_c_docs.md)

### `PROTOPT_WILDCARD`

```
        if(data->state.wildcardmatch &&
           ((data->conn->handler->flags & PROTOPT_WILDCARD) == 0)) {
          data->wildcard->state = CURLWC_...
```

[↑ Back to docs](multi_c_docs.md)

### `PSL`

```

#ifdef USE_LIBPSL
  /* Do the same for PSL. */
```

[↑ Back to docs](multi_c_docs.md)

### `Perform`

```
      if(dns) {
        /* Perform the next step in the connection phase, and then move on
           to the WAITCONNECT state */
```

[↑ Back to docs](multi_c_docs.md)

### `Point`

```

  /* Point to the shared or multi handle connection cache */
  if(data->share && (data->share->specifier & (1<< CURL_LOCK_DATA_CONNECT)))
```

[↑ Back to docs](multi_c_docs.md)

### `Prevent`

```

  /* Prevent users from adding same easy handle more than once and prevent
     adding to more than one multi stack */
```

[↑ Back to docs](multi_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](multi_c_docs.md)


## Q

### `Quote`

```
 *
 * Quote from README.multi_socket:
 *
```

[↑ Back to docs](multi_c_docs.md)


## R

### `RATELIMITING`

```
  "PERFORMING",
  "RATELIMITING",
  "DONE",
```

[↑ Back to docs](multi_c_docs.md)

### `READ`

```
  struct Curl_hash transfers; /* hash of transfers using this socket */
  unsigned int action;  /* what combined action READ/WRITE this socket waits
 ...
```

[↑ Back to docs](multi_c_docs.md)

### `README`

```
 *
 * Quote from README.multi_socket:
 *
```

[↑ Back to docs](multi_c_docs.md)

### `RESOLVING`

```
  "CONNECT",
  "RESOLVING",
  "CONNECTING",
```

[↑ Back to docs](multi_c_docs.md)

### `Remember`

```

  if(!mresult) /* Remember for next time */
    memcpy(&data->last_poll, &cur_poll, sizeof(cur_poll));
```

[↑ Back to docs](multi_c_docs.md)

### `Remove`

```
       safely do this here since connection is killed. */
    streamclose(data->conn, "Removed with partial response");
  }
```

[↑ Back to docs](multi_c_docs.md)

### `Removed`

```
       safely do this here since connection is killed. */
    streamclose(data->conn, "Removed with partial response");
  }
```

[↑ Back to docs](multi_c_docs.md)

### `Removes`

```
 *
 * Removes the expire timer. Marks it as done.
 *
```

[↑ Back to docs](multi_c_docs.md)

### `Removing`

```

  connclose(conn, "Removing connect-only easy handle");

```

[↑ Back to docs](multi_c_docs.md)

### `Reset`

```
#ifdef USE_WINSOCK
/* Reset FD_WRITE for TCP sockets. Nothing is actually sent. UDP sockets cannot
 * be reset this way because an empty datagram woul...
```

[↑ Back to docs](multi_c_docs.md)

### `Resolving`

```
    /* connection filters are not involved in this phase. It's ok if we get no
     * sockets to wait for. Resolving can wake up from other sources. *...
```

[↑ Back to docs](multi_c_docs.md)

### `Return`

```

/* Return TRUE if the application asked for multiplexing */
bool Curl_multiplex_wanted(const struct Curl_multi *multi)
```

[↑ Back to docs](multi_c_docs.md)

### `Returns`

```
 *
 * Returns TRUE/FALSE whether the state is changed to trigger a CONNECT_PEND
 * => CONNECT action.
```

[↑ Back to docs](multi_c_docs.md)


## S

### `SEND_ERROR`

```
        }
        else if((CURLE_SEND_ERROR == result) &&
                data->conn->bits.reuse) {
```

[↑ Back to docs](multi_c_docs.md)

### `SETUP`

```
  "PENDING",
  "SETUP",
  "CONNECT",
```

[↑ Back to docs](multi_c_docs.md)

### `SIGPIPE`

```
{
#if defined(HAVE_SIGNAL) && defined(SIGPIPE) && !defined(HAVE_MSG_NOSIGNAL)
  /* restore the signal handler for SIGPIPE before we get back */
```

[↑ Back to docs](multi_c_docs.md)

### `SIGPIPE_VARIABLE`

```
  struct curltime now = Curl_now();
  SIGPIPE_VARIABLE(pipe_st);

```

[↑ Back to docs](multi_c_docs.md)

### `SOCKERRNO`

```
            if(nread <= 0) {
              if(nread < 0 && EINTR == SOCKERRNO)
                continue;
```

[↑ Back to docs](multi_c_docs.md)

### `SOCK_STREAM`

```
  int l = (int)sizeof(t);
  if(!getsockopt(s, SOL_SOCKET, SO_TYPE, (char *)&t, &l) && t == SOCK_STREAM)
    send(s, NULL, 0, 0);
```

[↑ Back to docs](multi_c_docs.md)

### `SOL_SOCKET`

```
  int l = (int)sizeof(t);
  if(!getsockopt(s, SOL_SOCKET, SO_TYPE, (char *)&t, &l) && t == SOCK_STREAM)
    send(s, NULL, 0, 0);
```

[↑ Back to docs](multi_c_docs.md)

### `SO_TYPE`

```
  int l = (int)sizeof(t);
  if(!getsockopt(s, SOL_SOCKET, SO_TYPE, (char *)&t, &l) && t == SOCK_STREAM)
    send(s, NULL, 0, 0);
```

[↑ Back to docs](multi_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](multi_c_docs.md)

### `STATE`

```
  CURLMstate oldstate = data->mstate;
  static const init_multistate_func finit[MSTATE_LAST] = {
    NULL,              /* INIT */
```

[↑ Back to docs](multi_c_docs.md)

### `Scan`

```
{
  /* Scan through all the easy handles to get the file descriptors set.
     Some easy handles may not have connected to the remote host yet,
```

[↑ Back to docs](multi_c_docs.md)

### `Set`

```

  /* Set the timeout for this handle to expire really soon so that it will
     be taken care of even when this handle is added in the midst of opera...
```

[↑ Back to docs](multi_c_docs.md)

### `Setup`

```
    case MSTATE_SETUP:
      /* Transitional state. Setup things for a new transfer. The handle
         can come back to this state on a redirect. */
```

[↑ Back to docs](multi_c_docs.md)

### `Should`

```

/* multi->proto_hash destructor. Should never be called as elements
 * MUST be added with their own destructor */
```

[↑ Back to docs](multi_c_docs.md)

### `Simply`

```
  /*
   * Simply remove all expired timers from the splay since handles are dealt
   * with unconditionally by this function and curl_multi_timeout() ...
```

[↑ Back to docs](multi_c_docs.md)

### `Since`

```
     when only the curl_multi_socket() API is used. During that flow, only
     sockets that time-out or have actions will be dealt with. Since this
 ...
```

[↑ Back to docs](multi_c_docs.md)

### `SingleRequest`

```
  if(!rc) {
    struct SingleRequest *k = &data->req;

```

[↑ Back to docs](multi_c_docs.md)

### `Skip`

```
       multi_handle_timeout(data, nowp, &stream_error, &result, FALSE))
      /* Skip the statemachine and go directly to error handling section. */
 ...
```

[↑ Back to docs](multi_c_docs.md)

### `Socket`

```
    if(last_action && (last_action != cur_action)) {
      /* Socket was used already, but different action now */
      if(last_action & CURL_POLL_IN...
```

[↑ Back to docs](multi_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](multi_c_docs.md)

### `Some`

```
 *
 * "Some tests at 7000 and 9000 connections showed that the socket hash lookup
 * is somewhat of a bottle neck. Its current implementation may be a...
```

[↑ Back to docs](multi_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multi_c_docs.md)

### `Still`

```
  CURL_SOCKET_HASH_TABLE_SIZE should be a prime number. Increasing it from 97
  to 911 takes on a 32-bit machine 4 x 804 = 3211 more bytes. Still, eve...
```

[↑ Back to docs](multi_c_docs.md)

### `Stop`

```
  if(data->state.done)
    /* Stop if multi_done() has already been called */
    return CURLE_OK;
```

[↑ Back to docs](multi_c_docs.md)


## T

### `TCP`

```
#ifdef USE_WINSOCK
/* Reset FD_WRITE for TCP sockets. Nothing is actually sent. UDP sockets cannot
 * be reset this way because an empty datagram woul...
```

[↑ Back to docs](multi_c_docs.md)

### `TIMER_POSTQUEUE`

```
      if(!result) {
        *nowp = Curl_pgrsTime(data, TIMER_POSTQUEUE);
        if(async)
```

[↑ Back to docs](multi_c_docs.md)

### `TIMER_PRETRANSFER`

```
  data->req.chunk = FALSE;
  Curl_pgrsTime(data, TIMER_PRETRANSFER);
}
```

[↑ Back to docs](multi_c_docs.md)

### `TIMER_STARTOP`

```
      multistate(data, MSTATE_SETUP);
      (void)Curl_pgrsTime(data, TIMER_STARTOP);
      FALLTHROUGH();
```

[↑ Back to docs](multi_c_docs.md)

### `TIMER_STARTSINGLE`

```
         can come back to this state on a redirect. */
      *nowp = Curl_pgrsTime(data, TIMER_STARTSINGLE);
      if(data->set.timeout)
```

[↑ Back to docs](multi_c_docs.md)

### `TRHASH_SIZE`

```

#define TRHASH_SIZE 13
static size_t trhash(void *key, size_t key_length, size_t slots_num)
```

[↑ Back to docs](multi_c_docs.md)

### `TRUE`

```
#define GOOD_MULTI_HANDLE(x) \
  (((x) && (x)->magic == CURL_MULTI_HANDLE)? TRUE: \
  (DEBUGASSERT(!(x)), FALSE))
```

[↑ Back to docs](multi_c_docs.md)

### `TUNNELING`

```
  "CONNECTING",
  "TUNNELING",
  "PROTOCONNECT",
```

[↑ Back to docs](multi_c_docs.md)

### `Tell`

```
/*
 * Tell the application it should update its timers, if it subscribes to the
 * update timer callback.
```

[↑ Back to docs](multi_c_docs.md)

### `That`

```
       Curl_update_timer() to trigger a callback to the app again even if the
       same timeout is still the one to run after this call. That handle...
```

[↑ Back to docs](multi_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multi_c_docs.md)

### `There`

```
      if(CURLE_NO_CONNECTION_AVAILABLE == result) {
        /* There was no connection available. We will go to the pending
           state and wait ...
```

[↑ Back to docs](multi_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multi_c_docs.md)

### `Transfer`

```
           result != CURLE_HTTP2_STREAM)
          streamclose(data->conn, "Transfer returned error");

```

[↑ Back to docs](multi_c_docs.md)

### `Transitional`

```
    case MSTATE_INIT:
      /* Transitional state. init this transfer. A handle never comes
         back to this state. */
```

[↑ Back to docs](multi_c_docs.md)


## U

### `UDP`

```
#ifdef USE_WINSOCK
/* Reset FD_WRITE for TCP sockets. Nothing is actually sent. UDP sockets cannot
 * be reset this way because an empty datagram woul...
```

[↑ Back to docs](multi_c_docs.md)

### `UINT_MAX`

```
    uarg = va_arg(param, unsigned long);
    if(uarg <= UINT_MAX)
      multi->maxconnects = (unsigned int)uarg;
```

[↑ Back to docs](multi_c_docs.md)

### `URL`

```
/*
  CURL_SOCKET_HASH_TABLE_SIZE should be a prime number. Increasing it from 97
  to 911 takes on a 32-bit machine 4 x 804 = 3211 more bytes. Still, ...
```

[↑ Back to docs](multi_c_docs.md)

### `USE_EVENTFD`

```
#if defined(ENABLE_WAKEUP) && !defined(USE_WINSOCK)
#ifdef USE_EVENTFD
  const void *buf;
```

[↑ Back to docs](multi_c_docs.md)

### `USE_LIBPSL`

```

#ifdef USE_LIBPSL
  /* Do the same for PSL. */
```

[↑ Back to docs](multi_c_docs.md)

### `USE_NTLM`

```
  if((data->set.reuse_forbid
#if defined(USE_NTLM)
      && !(conn->http_ntlm_state == NTLMSTATE_TYPE2 ||
```

[↑ Back to docs](multi_c_docs.md)

### `USE_SPNEGO`

```
#endif
#if defined(USE_SPNEGO)
      && !(conn->http_negotiate_state == GSS_AUTHRECV ||
```

[↑ Back to docs](multi_c_docs.md)

### `USE_WINSOCK`

```

#ifdef USE_WINSOCK
  multi->wsa_event = WSACreateEvent();
```

[↑ Back to docs](multi_c_docs.md)

### `Unless`

```

       Unless this protocol does not have any protocol-connect callback, as
       then we know we are done. */
```

[↑ Back to docs](multi_c_docs.md)

### `Unmatched`

```
    if(!entry) {
      /* Unmatched socket, we cannot act on it but we ignore this fact. In
         real-world tests it has been proved that libevent...
```

[↑ Back to docs](multi_c_docs.md)

### `Update`

```

      /* Update sockets here, because the socket(s) may have been
         closed and the application thus needs to be told, even if it
```

[↑ Back to docs](multi_c_docs.md)

### `Use`

```
   * and connection filters.
   * Use the shorter one of the internal and the caller requested timeout. */
  (void)multi_timeout(multi, &timeout_inter...
```

[↑ Back to docs](multi_c_docs.md)

### `Used`

```
 *
 * Used by the connect code to tell the multi_socket code that one of the
 * sockets we were using is about to be closed. This function will then
```

[↑ Back to docs](multi_c_docs.md)


## V

### `Verify`

```

  /* Verify that we got a somewhat good easy handle too */
  if(!GOOD_EASY_HANDLE(data))
```

[↑ Back to docs](multi_c_docs.md)


## W

### `WAITCONNECT`

```
        else {
          /* after the connect has been sent off, go WAITCONNECT unless the
             protocol connect is already done and we can go...
```

[↑ Back to docs](multi_c_docs.md)

### `WAITDO`

```
             protocol connect is already done and we can go directly to
             WAITDO or DO! */
          rc = CURLM_CALL_MULTI_PERFORM;
```

[↑ Back to docs](multi_c_docs.md)

### `WARNING`

```
  if(!multi->warned) {
    infof(data, "!!! WARNING !!!");
    infof(data, "This is a debug build of libcurl, "
```

[↑ Back to docs](multi_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multi_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multi_c_docs.md)

### `WRITE`

```
  struct Curl_hash transfers; /* hash of transfers using this socket */
  unsigned int action;  /* what combined action READ/WRITE this socket waits
 ...
```

[↑ Back to docs](multi_c_docs.md)

### `WSA`

```
#ifdef USE_WINSOCK
  multi->wsa_event = WSACreateEvent();
  if(multi->wsa_event == WSA_INVALID_EVENT)
```

[↑ Back to docs](multi_c_docs.md)

### `WSACloseEvent`

```
#ifdef USE_WINSOCK
    WSACloseEvent(multi->wsa_event);
#else
```

[↑ Back to docs](multi_c_docs.md)

### `WSACreateEvent`

```
#ifdef USE_WINSOCK
  multi->wsa_event = WSACreateEvent();
  if(multi->wsa_event == WSA_INVALID_EVENT)
```

[↑ Back to docs](multi_c_docs.md)

### `WSAEWOULDBLOCK`

```
#ifdef USE_WINSOCK
        return_success = WSAEWOULDBLOCK == err;
#else
```

[↑ Back to docs](multi_c_docs.md)

### `WSAEnumNetworkEvents`

```
 * "On Windows the internal state of FD_WRITE as returned from
 * WSAEnumNetworkEvents is only reset after successful send()."
 */
```

[↑ Back to docs](multi_c_docs.md)

### `WSAEventSelect`

```
    if(mask) {
      if(WSAEventSelect(cpfds.pfds[i].fd, multi->wsa_event, mask) != 0) {
        result = CURLM_OUT_OF_MEMORY;
```

[↑ Back to docs](multi_c_docs.md)

### `WSANETWORKEVENTS`

```
#ifdef USE_WINSOCK
  WSANETWORKEVENTS wsa_events;
  DEBUGASSERT(multi->wsa_event != WSA_INVALID_EVENT);
```

[↑ Back to docs](multi_c_docs.md)

### `WSAResetEvent`

```

      WSAResetEvent(multi->wsa_event);
#else
```

[↑ Back to docs](multi_c_docs.md)

### `WSASetEvent`

```
#ifdef USE_WINSOCK
  if(WSASetEvent(multi->wsa_event))
    return CURLM_OK;
```

[↑ Back to docs](multi_c_docs.md)

### `WSAWaitForMultipleEvents`

```
    else { /* now wait... if not ready during the pre-check (pollrc == 0) */
      WSAWaitForMultipleEvents(1, &multi->wsa_event, FALSE, (DWORD)timeou...
```

[↑ Back to docs](multi_c_docs.md)

### `WSA_INVALID_EVENT`

```
  multi->wsa_event = WSACreateEvent();
  if(multi->wsa_event == WSA_INVALID_EVENT)
    goto error;
```

[↑ Back to docs](multi_c_docs.md)

### `Wait`

```
    else { /* now wait... if not ready during the pre-check (pollrc == 0) */
      WSAWaitForMultipleEvents(1, &multi->wsa_event, FALSE, (DWORD)timeou...
```

[↑ Back to docs](multi_c_docs.md)

### `When`

```
  case CURLE_WRITE_ERROR:
    /* When we are aborted due to a callback return code it basically have to
       be counted as premature as there is tro...
```

[↑ Back to docs](multi_c_docs.md)

### `WildcardData`

```
            if(data->state.wildcardmatch) {
              struct WildcardData *wc = data->wildcard;
              if(wc->state == CURLWC_DONE || wc->s...
```

[↑ Back to docs](multi_c_docs.md)

### `Will`

```
  (void)p;
  /* Will always be FALSE. Cannot use a 0 assert here since compilers
   * are not in agreement if they then want a NORETURN attribute or
```

[↑ Back to docs](multi_c_docs.md)

### `WinSock`

```
#ifdef USE_WINSOCK
    if(cpfds.n)         /* just pre-check with WinSock */
      pollrc = Curl_poll(cpfds.pfds, cpfds.n, 0);
```

[↑ Back to docs](multi_c_docs.md)

### `Windows`

```
 *
 * "On Windows the internal state of FD_WRITE as returned from
 * WSAEnumNetworkEvents is only reset after successful send()."
```

[↑ Back to docs](multi_c_docs.md)

### `With`

```
    }
    /* With WinSock, we have to run the following section unconditionally
       to call WSAEventSelect(fd, event, 0) on all the sockets */
```

[↑ Back to docs](multi_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multi_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
