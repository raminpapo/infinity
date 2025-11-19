# Keywords Index: conncache.c

**Source:** `third_party/curl/lib/conncache.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](conncache_c_docs.md)

### `API`

```
    /* With an empty pollset, all previously polled sockets will be removed
     * via the multi_socket API callback. */
    memset(&ps, 0, sizeof(ps)...
```

[↑ Back to docs](conncache_c_docs.md)

### `APP`

```
  /* treat the connection as aborted in CONNECT_ONLY situations, we do
   * not know what the APP did with it. */
  if(conn->connect_only)
```

[↑ Back to docs](conncache_c_docs.md)

### `Add`

```

/* Add a connection to a bundle */
static void bundle_add_conn(struct connectbundle *bundle,
```

[↑ Back to docs](conncache_c_docs.md)

### `Added`

```

  DEBUGF(infof(data, "Added connection %" CURL_FORMAT_CURL_OFF_T ". "
               "The cache now contains %zu members",
```

[↑ Back to docs](conncache_c_docs.md)

### `Attempt`

```
  if(!done) {
    /* Attempt to shutdown the connection right away. */
    Curl_attach_connection(data, conn);
```

[↑ Back to docs](conncache_c_docs.md)

### `a_few_on_stack`

```
{
  struct pollfd a_few_on_stack[NUM_POLLS_ON_STACK];
  struct curl_pollfds cpfds;
```

[↑ Back to docs](conncache_c_docs.md)

### `abort`

```
                               struct connectdata *conn,
                               bool aborted);
static void connc_disconnect(struct Curl_easy *...
```

[↑ Back to docs](conncache_c_docs.md)

### `aborted`

```
                               struct connectdata *conn,
                               bool aborted);
static void connc_disconnect(struct Curl_easy *...
```

[↑ Back to docs](conncache_c_docs.md)

### `activity`

```

    /* wait for activity, timeout or "nothing" */
    timespent = Curl_timediff(Curl_now(), started);
```

[↑ Back to docs](conncache_c_docs.md)

### `added`

```
  /* The bundle pointer can be NULL, since this function can be called
     due to a failed connection attempt, before being added to a bundle */
  if...
```

[↑ Back to docs](conncache_c_docs.md)

### `age`

```
    if(!CONN_INUSE(conn)) {
      /* Set higher score for the age passed since the connection was used */
      score = Curl_timediff(now, conn->lastu...
```

[↑ Back to docs](conncache_c_docs.md)

### `all`

```
                                          struct connectdata *conn);
static void connc_shutdown_all(struct conncache *connc, int timeout_ms);

```

[↑ Back to docs](conncache_c_docs.md)

### `allocate`

```
{
  /* allocate a new easy handle to use when closing cached connections */
  connc->closure_handle = curl_easy_init();
```

[↑ Back to docs](conncache_c_docs.md)

### `allocations`

```
   * handler belonging to the connection. Protocols like 'file:' rely on
   * being invoked to clean up their allocations in the easy handle.
   * Whe...
```

[↑ Back to docs](conncache_c_docs.md)

### `allow`

```
   * via `Curl_conncache_discard_conn()`, e.g. when the transfer failed
   * or does not allow connection reuse.
   * Using the original handle is nec...
```

[↑ Back to docs](conncache_c_docs.md)

### `already`

```
 * Pass TRUE/FALSE in the 'lock' argument depending on if the parent function
 * already holds the lock or not.
 */
```

[↑ Back to docs](conncache_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_c_docs.md)

### `another`

```
  if(conn_candidate) {
    /* remove it to prevent another thread from nicking it */
    bundle_remove_conn(bundle, conn_candidate);
```

[↑ Back to docs](conncache_c_docs.md)

### `any`

```
    if(conn_candidate) {
      /* Use the closure handle for this disconnect so that anything that
         happens during the disconnect is not store...
```

[↑ Back to docs](conncache_c_docs.md)

### `anything`

```
    if(conn_candidate) {
      /* Use the closure handle for this disconnect so that anything that
         happens during the disconnect is not store...
```

[↑ Back to docs](conncache_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](conncache_c_docs.md)

### `argument`

```
 *
 * Pass TRUE/FALSE in the 'lock' argument depending on if the parent function
 * already holds the lock or not.
```

[↑ Back to docs](conncache_c_docs.md)

### `associated`

```
      /* Use the closure handle for this disconnect so that anything that
         happens during the disconnect is not stored and associated with the...
```

[↑ Back to docs](conncache_c_docs.md)

### `async`

```

    /* possible left-overs from the async name resolvers */
    Curl_resolver_cancel(data);
```

[↑ Back to docs](conncache_c_docs.md)

### `attached`

```

  /* We expect to be attached when called */
  DEBUGASSERT(data->conn == conn);
```

[↑ Back to docs](conncache_c_docs.md)

### `attempt`

```
  /* The bundle pointer can be NULL, since this function can be called
     due to a failed connection attempt, before being added to a bundle */
  if...
```

[↑ Back to docs](conncache_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `away`

```
  if(!done) {
    /* Attempt to shutdown the connection right away. */
    Curl_attach_connection(data, conn);
```

[↑ Back to docs](conncache_c_docs.md)


## B

### `BUNDLE_UNKNOWN`

```
  (*bundlep)->num_connections = 0;
  (*bundlep)->multiuse = BUNDLE_UNKNOWN;

```

[↑ Back to docs](conncache_c_docs.md)

### `Bundle`

```

  fprintf(stderr, "=Bundle cache=\n");

```

[↑ Back to docs](conncache_c_docs.md)

### `back`

```

   The conncache lock is still held when the callback is called. It needs it,
   so that it can safely continue traversing the lists once the callbac...
```

[↑ Back to docs](conncache_c_docs.md)

### `bad`

```
  if(!connc->closure_handle)
    return 1; /* bad */
  connc->closure_handle->state.internal = true;
```

[↑ Back to docs](conncache_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](conncache_c_docs.md)

### `because`

```
    while(curr) {
      /* Yes, we need to update curr before calling func(), because func()
         might decide to remove the connection */
```

[↑ Back to docs](conncache_c_docs.md)

### `been`

```
/*
 * This function finds the connection in the connection bundle that has been
 * unused for the longest time.
```

[↑ Back to docs](conncache_c_docs.md)

### `before`

```
  /* The bundle pointer can be NULL, since this function can be called
     due to a failed connection attempt, before being added to a bundle */
  if...
```

[↑ Back to docs](conncache_c_docs.md)

### `being`

```
  /* The bundle pointer can be NULL, since this function can be called
     due to a failed connection attempt, before being added to a bundle */
  if...
```

[↑ Back to docs](conncache_c_docs.md)

### `belonging`

```
   * Using the original handle is necessary for shutting down the protocol
   * handler belonging to the connection. Protocols like 'file:' rely on
  ...
```

[↑ Back to docs](conncache_c_docs.md)

### `best`

```
  else {
    /* No multi available. Make a best-effort shutdown + close */
    infof(data, "closing connection #%" CURL_FORMAT_CURL_OFF_T,
```

[↑ Back to docs](conncache_c_docs.md)

### `bits`

```
#ifndef CURL_DISABLE_PROXY
  if(conn->bits.httpproxy && !conn->bits.tunnel_proxy) {
    hostname = conn->http_proxy.host.name;
```

[↑ Back to docs](conncache_c_docs.md)

### `blocking`

```

  /* Add the connection to our shutdown list for non-blocking shutdown
   * during multi processing. */
```

[↑ Back to docs](conncache_c_docs.md)

### `bool`

```
                               struct connectdata *conn,
                               bool aborted);
static void connc_disconnect(struct Curl_easy *...
```

[↑ Back to docs](conncache_c_docs.md)

### `both`

```

  /* we are done when any failed or both report success */
  *done = (r1 || r2 || (done1 && done2));
```

[↑ Back to docs](conncache_c_docs.md)

### `bound`

```
 * This function MUST NOT reset state in the Curl_easy struct if that
 * is not strictly bound to the life-time of *this* particular connection.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `break`

```
      }
      break;
    }
```

[↑ Back to docs](conncache_c_docs.md)

### `buf`

```
/* creates a key to find a bundle for this connection */
static void hashkey(struct connectdata *conn, char *buf, size_t len)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `bundle`

```

static CURLcode bundle_create(struct connectbundle **bundlep)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `bundle_add_conn`

```
/* Add a connection to a bundle */
static void bundle_add_conn(struct connectbundle *bundle,
                            struct connectdata *conn)
```

[↑ Back to docs](conncache_c_docs.md)

### `bundle_candidate`

```
  struct connectbundle *bundle;
  struct connectbundle *bundle_candidate = NULL;

```

[↑ Back to docs](conncache_c_docs.md)

### `bundle_create`

```

static CURLcode bundle_create(struct connectbundle **bundlep)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `bundle_destroy`

```

static void bundle_destroy(struct connectbundle *bundle)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `bundle_node`

```
{
  Curl_llist_append(&bundle->conn_list, conn, &conn->bundle_node);
  conn->bundle = bundle;
```

[↑ Back to docs](conncache_c_docs.md)

### `bundle_remove_conn`

```
/* Remove a connection from a bundle */
static int bundle_remove_conn(struct connectbundle *bundle,
                              struct connectdata *...
```

[↑ Back to docs](conncache_c_docs.md)

### `bundlep`

```

static CURLcode bundle_create(struct connectbundle **bundlep)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](conncache_c_docs.md)


## C

### `CCACHE`

```
  if(CONN_INUSE(conn) && !aborted) {
    DEBUGF(infof(data, "[CCACHE] not discarding #%" CURL_FORMAT_CURL_OFF_T
                       " still in use ...
```

[↑ Back to docs](conncache_c_docs.md)

### `CONNCACHE_LOCK`

```
  size_t num;
  CONNCACHE_LOCK(data);
  num = data->state.conn_cache->num_conn;
```

[↑ Back to docs](conncache_c_docs.md)

### `CONNCACHE_UNLOCK`

```
  num = data->state.conn_cache->num_conn;
  CONNCACHE_UNLOCK(data);
  return num;
```

[↑ Back to docs](conncache_c_docs.md)

### `CONNECT_ONLY`

```

  /* treat the connection as aborted in CONNECT_ONLY situations, we do
   * not know what the APP did with it. */
```

[↑ Back to docs](conncache_c_docs.md)

### `CONN_INUSE`

```

    if(!CONN_INUSE(conn)) {
      /* Set higher score for the age passed since the connection was used */
```

[↑ Back to docs](conncache_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](conncache_c_docs.md)

### `CURLE_OK`

```
  Curl_llist_init(&(*bundlep)->conn_list, NULL);
  return CURLE_OK;
}
```

[↑ Back to docs](conncache_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!*bundlep)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](conncache_c_docs.md)

### `CURLMIN`

```

  Curl_poll(cpfds.pfds, cpfds.n, CURLMIN(timeout_ms, 1000));

```

[↑ Back to docs](conncache_c_docs.md)

### `CURLMcode`

```
                                            struct connectdata *conn);
static CURLMcode connc_update_shutdown_ev(struct Curl_multi *multi,
           ...
```

[↑ Back to docs](conncache_c_docs.md)

### `CURL_DEBUG`

```
 #ifdef DEBUGBUILD
  if(getenv("CURL_DEBUG"))
    connc->closure_handle->set.verbose = true;
```

[↑ Back to docs](conncache_c_docs.md)

### `CURL_DISABLE_PROXY`

```
  DEBUGASSERT(len >= HASHKEY_SIZE);
#ifndef CURL_DISABLE_PROXY
  if(conn->bits.httpproxy && !conn->bits.tunnel_proxy) {
```

[↑ Back to docs](conncache_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```

  DEBUGF(infof(data, "Added connection %" CURL_FORMAT_CURL_OFF_T ". "
               "The cache now contains %zu members",
```

[↑ Back to docs](conncache_c_docs.md)

### `CURL_GRACEFUL_SHUTDOWN`

```
  {
    char *p = getenv("CURL_GRACEFUL_SHUTDOWN");
    if(p) {
```

[↑ Back to docs](conncache_c_docs.md)

### `CURLcode`

```

static CURLcode bundle_create(struct connectbundle **bundlep)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `Cleanup`

```

    /* Cleanup NTLM connection-related data */
    Curl_http_auth_cleanup_ntlm(conn);
```

[↑ Back to docs](conncache_c_docs.md)

### `Connection`

```
  if(maxconnects && Curl_conncache_size(data) > maxconnects) {
    infof(data, "Connection cache is full, closing the oldest one");

```

[↑ Back to docs](conncache_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_attach_connection`

```
    /* Attempt to shutdown the connection right away. */
    Curl_attach_connection(data, conn);
    connc_run_conn_shutdown(data, conn, &done);
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_close`

```
  Curl_hostcache_clean(data, data->dns.hostcache);
  Curl_close(&data);
  sigpipe_restore(&pipe_st);
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conn_adjust_pollset`

```
      Curl_attach_connection(connc->closure_handle, conn);
      Curl_conn_adjust_pollset(connc->closure_handle, &ps);
      Curl_detach_connection(co...
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conn_close`

```
                 conn->connection_id));
  Curl_conn_close(data, SECONDARYSOCKET);
  Curl_conn_close(data, FIRSTSOCKET);
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conn_free`

```

  Curl_conn_free(data, conn);
}
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conn_is_connected`

```

  if(!conn->connect_only && Curl_conn_is_connected(conn, FIRSTSOCKET))
    r1 = Curl_conn_shutdown(data, FIRSTSOCKET, &done1);
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conn_shutdown`

```
  if(!conn->connect_only && Curl_conn_is_connected(conn, FIRSTSOCKET))
    r1 = Curl_conn_shutdown(data, FIRSTSOCKET, &done1);
  else {
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conn_shutdown_timeleft`

```
      }
      ms = Curl_conn_shutdown_timeleft(conn, nowp);
      if(ms && ms < next_from_now_ms)
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_add_conn`

```

CURLcode Curl_conncache_add_conn(struct Curl_easy *data)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_add_pollfds`

```

CURLcode Curl_conncache_add_pollfds(struct conncache *connc,
                                    struct curl_pollfds *cpfds)
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_add_waitfds`

```

CURLcode Curl_conncache_add_waitfds(struct conncache *connc,
                                    struct curl_waitfds *cwfds)
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_close_all_connections`

```

void Curl_conncache_close_all_connections(struct conncache *connc)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_destroy`

```

void Curl_conncache_destroy(struct conncache *connc)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_discard_conn`

```
   * the connection. It is present when the connection is being shut down
   * via `Curl_conncache_discard_conn()`, e.g. when the transfer failed
   *...
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_disconnect`

```

void Curl_conncache_disconnect(struct Curl_easy *data,
                               struct connectdata *conn,
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_extract_bundle`

```
struct connectdata *
Curl_conncache_extract_bundle(struct Curl_easy *data,
                              struct connectbundle *bundle)
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_extract_oldest`

```

    conn_candidate = Curl_conncache_extract_oldest(data);
    if(conn_candidate) {
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_find_bundle`

```
struct connectbundle *
Curl_conncache_find_bundle(struct Curl_easy *data,
                           struct connectdata *conn,
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_foreach`

```
 */
bool Curl_conncache_foreach(struct Curl_easy *data,
                            struct conncache *connc,
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_init`

```

int Curl_conncache_init(struct conncache *connc,
                        struct Curl_multi *multi, size_t size)
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_multi_close_all`

```

void Curl_conncache_multi_close_all(struct Curl_multi *multi)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_multi_perform`

```

void Curl_conncache_multi_perform(struct Curl_multi *multi)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_multi_socket`

```

void Curl_conncache_multi_socket(struct Curl_multi *multi,
                                 curl_socket_t s, int ev_bitmask)
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_print`

```
/* Useful for debugging the connection cache */
void Curl_conncache_print(struct conncache *connc)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_remove_conn`

```
 */
void Curl_conncache_remove_conn(struct Curl_easy *data,
                                struct connectdata *conn, bool lock)
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_return_conn`

```
 */
bool Curl_conncache_return_conn(struct Curl_easy *data,
                                struct connectdata *conn)
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_conncache_size`

```
*/
size_t Curl_conncache_size(struct Curl_easy *data)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_detach_connection`

```
                       ", done=%d",conn->connection_id, done));
    Curl_detach_connection(data);
  }
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_easy`

```
static void connc_discard_conn(struct conncache *connc,
                               struct Curl_easy *last_data,
                               str...
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_expire`

```
  if(next_from_now_ms)
    Curl_expire(data, next_from_now_ms, EXPIRE_RUN_NOW);
}
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_hash_add`

```
{
  return Curl_hash_add(&connc->hash, key, strlen(key), bundle);
}
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_hash_delete`

```
         free_bundle_hash_entry() */
      Curl_hash_delete(&connc->hash, he->key, he->key_len);
      return;
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_hash_destroy`

```
  if(connc) {
    Curl_hash_destroy(&connc->hash);
    connc->multi = NULL;
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_hash_element`

```
  struct Curl_hash_iterator iter;
  struct Curl_hash_element *he;

```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_hash_init`

```

  Curl_hash_init(&connc->hash, size, Curl_hash_str,
                 Curl_str_key_compare, free_bundle_hash_entry);
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_hash_iterator`

```
{
  struct Curl_hash_iterator iter;
  struct Curl_hash_element *he;
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_hash_next_element`

```

  he = Curl_hash_next_element(&iter);
  while(he) {
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_hash_pick`

```
    hashkey(conn, key, sizeof(key));
    bundle = Curl_hash_pick(&connc->hash, key, strlen(key));
  }
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_hash_start_iterate`

```

  Curl_hash_start_iterate(&connc->hash, &iter);

```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_hash_str`

```

  Curl_hash_init(&connc->hash, size, Curl_hash_str,
                 Curl_str_key_compare, free_bundle_hash_entry);
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_hostcache_clean`

```
  sigpipe_apply(data, &pipe_st);
  Curl_hostcache_clean(data, data->dns.hostcache);
  Curl_close(&data);
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_http_auth_cleanup_negotiate`

```
    /* Cleanup NEGOTIATE connection-related data */
    Curl_http_auth_cleanup_negotiate(conn);

```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_http_auth_cleanup_ntlm`

```
    /* Cleanup NTLM connection-related data */
    Curl_http_auth_cleanup_ntlm(conn);

```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_llist_append`

```
{
  Curl_llist_append(&bundle->conn_list, conn, &conn->bundle_node);
  conn->bundle = bundle;
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_llist_count`

```
    connc->multi = NULL;
    DEBUGASSERT(!Curl_llist_count(&connc->shutdowns.conn_list));
  }
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_llist_element`

```
{
  struct Curl_llist_element *curr;

```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_llist_init`

```

  Curl_llist_init(&(*bundlep)->conn_list, NULL);
  return CURLE_OK;
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_llist_remove`

```
    if(curr->ptr == conn) {
      Curl_llist_remove(&bundle->conn_list, curr, NULL);
      bundle->num_connections--;
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_multi`

```
                                            struct connectdata *conn);
static CURLMcode connc_update_shutdown_ev(struct Curl_multi *multi,
           ...
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_multi_pollset_ev`

```
    memset(&ps, 0, sizeof(ps));
    (void)Curl_multi_pollset_ev(connc->multi, data, &ps, &conn->shutdown_poll);
  }
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_now`

```

  conn->lastused = Curl_now(); /* it was used up until now */
  if(maxconnects && Curl_conncache_size(data) > maxconnects) {
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_poll`

```

      result = Curl_pollfds_add_ps(cpfds, &ps);
      if(result) {
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_pollfds_add_ps`

```

      result = Curl_pollfds_add_ps(cpfds, &ps);
      if(result) {
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_pollfds_cleanup`

```
      if(result) {
        Curl_pollfds_cleanup(cpfds);
        goto out;
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_pollfds_init`

```

  Curl_pollfds_init(&cpfds, a_few_on_stack, NUM_POLLS_ON_STACK);

```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_resolv_unlock`

```
    if(conn->dns_entry) {
      Curl_resolv_unlock(data, conn->dns_entry);
      conn->dns_entry = NULL;
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_resolver_cancel`

```
    /* possible left-overs from the async name resolvers */
    Curl_resolver_cancel(data);

```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_str_key_compare`

```
  Curl_hash_init(&connc->hash, size, Curl_hash_str,
                 Curl_str_key_compare, free_bundle_hash_entry);
  connc->closure_handle->state.con...
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_strntolower`

```
#endif
  Curl_strntolower(buf, buf, len);
}
```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_timediff`

```
      /* Set higher score for the age passed since the connection was used */
      score = Curl_timediff(now, conn->lastused);

```

[↑ Back to docs](conncache_c_docs.md)

### `Curl_waitfds_add_ps`

```

      result = Curl_waitfds_add_ps(cwfds, &ps);
      if(result)
```

[↑ Back to docs](conncache_c_docs.md)

### `cache`

```
#include "sendf.h"
#include "conncache.h"
#include "http_negotiate.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `cached`

```
{
  /* allocate a new easy handle to use when closing cached connections */
  connc->closure_handle = curl_easy_init();
```

[↑ Back to docs](conncache_c_docs.md)

### `callback`

```

   The conncache lock is still held when the callback is called. It needs it,
   so that it can safely continue traversing the lists once the callbac...
```

[↑ Back to docs](conncache_c_docs.md)

### `called`

```

  /* The bundle pointer can be NULL, since this function can be called
     due to a failed connection attempt, before being added to a bundle */
```

[↑ Back to docs](conncache_c_docs.md)

### `calling`

```
    while(curr) {
      /* Yes, we need to update curr before calling func(), because func()
         might decide to remove the connection */
```

[↑ Back to docs](conncache_c_docs.md)

### `calls`

```

/* This function iterates the entire connection cache and calls the function
   func() with the connection pointer as the first argument and the supp...
```

[↑ Back to docs](conncache_c_docs.md)

### `can`

```

  /* The bundle pointer can be NULL, since this function can be called
     due to a failed connection attempt, before being added to a bundle */
```

[↑ Back to docs](conncache_c_docs.md)

### `cfilters`

```
#include "url.h"
#include "cfilters.h"
#include "progress.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `char`

```
/* creates a key to find a bundle for this connection */
static void hashkey(struct connectdata *conn, char *buf, size_t len)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `clean`

```

   NOTE: no locking is done here as this is presumably only done when cleaning
   up a cache!
```

[↑ Back to docs](conncache_c_docs.md)

### `cleaning`

```

   NOTE: no locking is done here as this is presumably only done when cleaning
   up a cache!
```

[↑ Back to docs](conncache_c_docs.md)

### `cleanups`

```
    if(conn->handler && conn->handler->disconnect) {
      /* This is set if protocol-specific cleanups should be made */
      DEBUGF(infof(data, "co...
```

[↑ Back to docs](conncache_c_docs.md)

### `close`

```
 *
 * Return TRUE if stored, FALSE if closed.
 */
```

[↑ Back to docs](conncache_c_docs.md)

### `closed`

```
 *
 * Return TRUE if stored, FALSE if closed.
 */
```

[↑ Back to docs](conncache_c_docs.md)

### `closing`

```
{
  /* allocate a new easy handle to use when closing cached connections */
  connc->closure_handle = curl_easy_init();
```

[↑ Back to docs](conncache_c_docs.md)

### `closure`

```
  /* allocate a new easy handle to use when closing cached connections */
  connc->closure_handle = curl_easy_init();
  if(!connc->closure_handle)
```

[↑ Back to docs](conncache_c_docs.md)

### `closure_handle`

```
  /* allocate a new easy handle to use when closing cached connections */
  connc->closure_handle = curl_easy_init();
  if(!connc->closure_handle)
```

[↑ Back to docs](conncache_c_docs.md)

### `code`

```
                                            struct connectdata *conn);
static CURLMcode connc_update_shutdown_ev(struct Curl_multi *multi,
           ...
```

[↑ Back to docs](conncache_c_docs.md)

### `come`

```
   * being invoked to clean up their allocations in the easy handle.
   * When a connection comes from the cache, the transfer is no longer
   * there...
```

[↑ Back to docs](conncache_c_docs.md)

### `comes`

```
   * being invoked to clean up their allocations in the easy handle.
   * When a connection comes from the cache, the transfer is no longer
   * there...
```

[↑ Back to docs](conncache_c_docs.md)

### `conn`

```
#include "sendf.h"
#include "conncache.h"
#include "http_negotiate.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `conn_cache`

```
                 Curl_str_key_compare, free_bundle_hash_entry);
  connc->closure_handle->state.conn_cache = connc;
  connc->multi = multi;
```

[↑ Back to docs](conncache_c_docs.md)

### `conn_candidate`

```
    data->multi->num_easy * 4: data->multi->maxconnects;
  struct connectdata *conn_candidate = NULL;

```

[↑ Back to docs](conncache_c_docs.md)

### `conn_list`

```

  Curl_llist_init(&(*bundlep)->conn_list, NULL);
  return CURLE_OK;
```

[↑ Back to docs](conncache_c_docs.md)

### `conn_to_host`

```
#endif
    if(conn->bits.conn_to_host)
      hostname = conn->conn_to_host.name;
```

[↑ Back to docs](conncache_c_docs.md)

### `connc`

```
#include "sendf.h"
#include "conncache.h"
#include "http_negotiate.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `connc_add_bundle`

```

static void *connc_add_bundle(struct conncache *connc,
                              char *key, struct connectbundle *bundle)
```

[↑ Back to docs](conncache_c_docs.md)

### `connc_close_all`

```

static void connc_close_all(struct conncache *connc)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `connc_discard_conn`

```

static void connc_discard_conn(struct conncache *connc,
                               struct Curl_easy *last_data,
```

[↑ Back to docs](conncache_c_docs.md)

### `connc_disconnect`

```
                               bool aborted);
static void connc_disconnect(struct Curl_easy *data,
                             struct connectdata *co...
```

[↑ Back to docs](conncache_c_docs.md)

### `connc_find_first_connection`

```
static struct connectdata *
connc_find_first_connection(struct conncache *connc)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `connc_perform`

```

static void connc_perform(struct conncache *connc)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `connc_remove_bundle`

```

static void connc_remove_bundle(struct conncache *connc,
                                struct connectbundle *bundle)
```

[↑ Back to docs](conncache_c_docs.md)

### `connc_remove_conn`

```

static void connc_remove_conn(struct conncache *connc,
                              struct connectdata *conn)
```

[↑ Back to docs](conncache_c_docs.md)

### `connc_run_conn_shutdown`

```
                             bool do_shutdown);
static void connc_run_conn_shutdown(struct Curl_easy *data,
                                    struct...
```

[↑ Back to docs](conncache_c_docs.md)

### `connc_run_conn_shutdown_handler`

```
                                    bool *done);
static void connc_run_conn_shutdown_handler(struct Curl_easy *data,
                                 ...
```

[↑ Back to docs](conncache_c_docs.md)

### `connc_shutdown_all`

```
                                          struct connectdata *conn);
static void connc_shutdown_all(struct conncache *connc, int timeout_ms);

```

[↑ Back to docs](conncache_c_docs.md)

### `connc_shutdown_discard_all`

```

static void connc_shutdown_discard_all(struct conncache *connc)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `connc_shutdown_discard_oldest`

```

static void connc_shutdown_discard_oldest(struct conncache *connc)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `connc_shutdown_wait`

```

static CURLcode connc_shutdown_wait(struct conncache *connc, int timeout_ms)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `connc_update_shutdown_ev`

```
                                            struct connectdata *conn);
static CURLMcode connc_update_shutdown_ev(struct Curl_multi *multi,
           ...
```

[↑ Back to docs](conncache_c_docs.md)

### `conncache`

```
#include "sendf.h"
#include "conncache.h"
#include "http_negotiate.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `conncache_shutdown_discard_all`

```

  DEBUGF(infof(connc->closure_handle, "conncache_shutdown_discard_all"));
  DEBUGASSERT(!connc->shutdowns.iter_locked);
```

[↑ Back to docs](conncache_c_docs.md)

### `connclose`

```
    /* This will remove the connection from the cache */
    connclose(conn, "kill all");
    Curl_conncache_remove_conn(connc->closure_handle, conn, ...
```

[↑ Back to docs](conncache_c_docs.md)

### `connect`

```
#include "sigpipe.h"
#include "connect.h"
#include "select.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `connect_only`

```
      if(!CONN_INUSE(conn) && !conn->bits.close &&
         !conn->connect_only) {
        /* Set higher score for the age passed since the connection...
```

[↑ Back to docs](conncache_c_docs.md)

### `connectbundle`

```

static CURLcode bundle_create(struct connectbundle **bundlep)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `connectdata`

```
                               struct Curl_easy *last_data,
                               struct connectdata *conn,
                               bo...
```

[↑ Back to docs](conncache_c_docs.md)

### `connection`

```

  (*bundlep)->num_connections = 0;
  (*bundlep)->multiuse = BUNDLE_UNKNOWN;
```

[↑ Back to docs](conncache_c_docs.md)

### `connection_id`

```
  bundle_add_conn(bundle, conn);
  conn->connection_id = connc->next_connection_id++;
  connc->num_conn++;
```

[↑ Back to docs](conncache_c_docs.md)

### `connections`

```

  (*bundlep)->num_connections = 0;
  (*bundlep)->multiuse = BUNDLE_UNKNOWN;
```

[↑ Back to docs](conncache_c_docs.md)

### `const`

```
{
  const char *hostname;
  long port = conn->remote_port;
```

[↑ Back to docs](conncache_c_docs.md)

### `contains`

```
  DEBUGF(infof(data, "Added connection %" CURL_FORMAT_CURL_OFF_T ". "
               "The cache now contains %zu members",
               conn->connec...
```

[↑ Back to docs](conncache_c_docs.md)

### `continue`

```
   The conncache lock is still held when the callback is called. It needs it,
   so that it can safely continue traversing the lists once the callback...
```

[↑ Back to docs](conncache_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](conncache_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `cpfds`

```
CURLcode Curl_conncache_add_pollfds(struct conncache *connc,
                                    struct curl_pollfds *cpfds)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `creates`

```

/* creates a key to find a bundle for this connection */
static void hashkey(struct connectdata *conn, char *buf, size_t len)
```

[↑ Back to docs](conncache_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `curl_easy_init`

```
  /* allocate a new easy handle to use when closing cached connections */
  connc->closure_handle = curl_easy_init();
  if(!connc->closure_handle)
```

[↑ Back to docs](conncache_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `curl_pollfds`

```
CURLcode Curl_conncache_add_pollfds(struct conncache *connc,
                                    struct curl_pollfds *cpfds)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](conncache_c_docs.md)

### `curl_socket_t`

```
void Curl_conncache_multi_socket(struct Curl_multi *multi,
                                 curl_socket_t s, int ev_bitmask)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `curl_waitfds`

```
CURLcode Curl_conncache_add_waitfds(struct conncache *connc,
                                    struct curl_waitfds *cwfds)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `curltime`

```
  timediff_t score;
  struct curltime now;
  struct connectdata *conn_candidate = NULL;
```

[↑ Back to docs](conncache_c_docs.md)

### `curr`

```
{
  struct Curl_llist_element *curr;

```

[↑ Back to docs](conncache_c_docs.md)

### `currently`

```

/* Returns number of connections currently held in the connection cache.
   Locks/unlocks the cache itself!
```

[↑ Back to docs](conncache_c_docs.md)

### `cut`

```

  /* put the numbers first so that the hostname gets cut off if too long */
#ifdef USE_IPV6
```

[↑ Back to docs](conncache_c_docs.md)

### `cwfds`

```
CURLcode Curl_conncache_add_waitfds(struct conncache *connc,
                                    struct curl_waitfds *cwfds)
{
```

[↑ Back to docs](conncache_c_docs.md)


## D

### `DEBUGASSERT`

```
{
  DEBUGASSERT(*bundlep == NULL);
  *bundlep = malloc(sizeof(struct connectbundle));
```

[↑ Back to docs](conncache_c_docs.md)

### `DEBUGBUILD`

```
  connc->closure_handle->state.internal = true;
 #ifdef DEBUGBUILD
  if(getenv("CURL_DEBUG"))
```

[↑ Back to docs](conncache_c_docs.md)

### `DEBUGF`

```

  DEBUGF(infof(data, "Added connection %" CURL_FORMAT_CURL_OFF_T ". "
               "The cache now contains %zu members",
```

[↑ Back to docs](conncache_c_docs.md)

### `Daniel`

```
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `Disconnects`

```
/*
 * Disconnects the given connection. Note the connection may not be the
 * primary connection, like when freeing room in the connection cache or
```

[↑ Back to docs](conncache_c_docs.md)

### `Does`

```
 *
 * Does not lock the connection cache!
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `Due`

```

  /* Due to errors/timeout, we might come here without being full ydone. */
  connc_shutdown_discard_all(connc);
```

[↑ Back to docs](conncache_c_docs.md)

### `daniel`

```
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `data`

```

#include "urldata.h"
#include "url.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `dead`

```

  /* We do not shutdown dead connections. The term 'dead' can be misleading
   * here, as we also mark errored connections/transfers as 'dead'.
```

[↑ Back to docs](conncache_c_docs.md)

### `debugging`

```
#if 0
/* Useful for debugging the connection cache */
void Curl_conncache_print(struct conncache *connc)
```

[↑ Back to docs](conncache_c_docs.md)

### `decide`

```
      /* Yes, we need to update curr before calling func(), because func()
         might decide to remove the connection */
      struct connectdata ...
```

[↑ Back to docs](conncache_c_docs.md)

### `define`

```

#define HASHKEY_SIZE 128

```

[↑ Back to docs](conncache_c_docs.md)

### `depending`

```
 *
 * Pass TRUE/FALSE in the 'lock' argument depending on if the parent function
 * already holds the lock or not.
```

[↑ Back to docs](conncache_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](conncache_c_docs.md)

### `destroyed`

```
    if(he->ptr == bundle) {
      /* The bundle is destroyed by the hash destructor function,
         free_bundle_hash_entry() */
```

[↑ Back to docs](conncache_c_docs.md)

### `destructor`

```
    if(he->ptr == bundle) {
      /* The bundle is destroyed by the hash destructor function,
         free_bundle_hash_entry() */
```

[↑ Back to docs](conncache_c_docs.md)

### `detached`

```

  /* the transfer must be detached from the connection */
  DEBUGASSERT(data && !data->conn);
```

[↑ Back to docs](conncache_c_docs.md)

### `details`

```
         'data' handle which already just finished a transfer and it is
         important that details from this (unrelated) disconnect does not
    ...
```

[↑ Back to docs](conncache_c_docs.md)

### `did`

```
    data->multi->num_easy * 4: data->multi->maxconnects;
  struct connectdata *conn_candidate = NULL;

```

[↑ Back to docs](conncache_c_docs.md)

### `disassociated`

```
 * in separately since the connection to get closed here is often already
 * disassociated from an easy handle.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `discard`

```

static void connc_discard_conn(struct conncache *connc,
                               struct Curl_easy *last_data,
```

[↑ Back to docs](conncache_c_docs.md)

### `discarding`

```
  if(CONN_INUSE(conn) && !aborted) {
    DEBUGF(infof(data, "[CCACHE] not discarding #%" CURL_FORMAT_CURL_OFF_T
                       " still in use ...
```

[↑ Back to docs](conncache_c_docs.md)

### `disconnect`

```
                               bool aborted);
static void connc_disconnect(struct Curl_easy *data,
                             struct connectdata *co...
```

[↑ Back to docs](conncache_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](conncache_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](conncache_c_docs.md)

### `dns`

```
  sigpipe_apply(data, &pipe_st);
  Curl_hostcache_clean(data, data->dns.hostcache);
  Curl_close(&data);
```

[↑ Back to docs](conncache_c_docs.md)

### `dns_entry`

```
  if(!conn->bits.shutdown_handler) {
    if(conn->dns_entry) {
      Curl_resolv_unlock(data, conn->dns_entry);
```

[↑ Back to docs](conncache_c_docs.md)

### `do_shutdown`

```
                             struct conncache *connc,
                             bool do_shutdown);
static void connc_run_conn_shutdown(struct Curl_...
```

[↑ Back to docs](conncache_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `does`

```
         'data' handle which already just finished a transfer and it is
         important that details from this (unrelated) disconnect does not
    ...
```

[↑ Back to docs](conncache_c_docs.md)

### `done`

```
                                    struct connectdata *conn,
                                    bool *done);
static void connc_run_conn_shutdown_han...
```

[↑ Back to docs](conncache_c_docs.md)

### `done1`

```
  CURLcode r1, r2;
  bool done1, done2;

```

[↑ Back to docs](conncache_c_docs.md)

### `done2`

```
  CURLcode r1, r2;
  bool done1, done2;

```

[↑ Back to docs](conncache_c_docs.md)

### `down`

```
                             struct conncache *connc,
                             bool do_shutdown);
static void connc_run_conn_shutdown(struct Curl_...
```

[↑ Back to docs](conncache_c_docs.md)

### `due`

```
  /* The bundle pointer can be NULL, since this function can be called
     due to a failed connection attempt, before being added to a bundle */
  if...
```

[↑ Back to docs](conncache_c_docs.md)

### `during`

```
      /* Use the closure handle for this disconnect so that anything that
         happens during the disconnect is not stored and associated with the...
```

[↑ Back to docs](conncache_c_docs.md)


## E

### `EXPIRE_RUN_NOW`

```
  if(next_from_now_ms)
    Curl_expire(data, next_from_now_ms, EXPIRE_RUN_NOW);
}
```

[↑ Back to docs](conncache_c_docs.md)

### `easy`

```
static void connc_discard_conn(struct conncache *connc,
                               struct Curl_easy *last_data,
                               str...
```

[↑ Back to docs](conncache_c_docs.md)

### `easy_pollset`

```
    struct Curl_llist_element *e;
    struct easy_pollset ps;
    struct connectdata *conn;
```

[↑ Back to docs](conncache_c_docs.md)

### `effort`

```
  else {
    /* No multi available. Make a best-effort shutdown + close */
    infof(data, "closing connection #%" CURL_FORMAT_CURL_OFF_T,
```

[↑ Back to docs](conncache_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `else`

```
 *
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](conncache_c_docs.md)

### `empty`

```
    DEBUGASSERT(connc == &data->multi->conn_cache);
    /* Start with an empty shutdown pollset, so out internal closure handle
     * is added to the...
```

[↑ Back to docs](conncache_c_docs.md)

### `endif`

```
    connc->closure_handle->set.verbose = true;
#endif

```

[↑ Back to docs](conncache_c_docs.md)

### `enext`

```
  struct Curl_llist_element *e = connc->shutdowns.conn_list.head;
  struct Curl_llist_element *enext;
  struct connectdata *conn;
```

[↑ Back to docs](conncache_c_docs.md)

### `entire`

```

/* This function iterates the entire connection cache and calls the function
   func() with the connection pointer as the first argument and the supp...
```

[↑ Back to docs](conncache_c_docs.md)

### `errored`

```
  /* We do not shutdown dead connections. The term 'dead' can be misleading
   * here, as we also mark errored connections/transfers as 'dead'.
   * I...
```

[↑ Back to docs](conncache_c_docs.md)

### `errors`

```

  /* Due to errors/timeout, we might come here without being full ydone. */
  connc_shutdown_discard_all(connc);
```

[↑ Back to docs](conncache_c_docs.md)

### `ev_bitmask`

```
void Curl_conncache_multi_socket(struct Curl_multi *multi,
                                 curl_socket_t s, int ev_bitmask)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `events`

```
    if(connc_update_shutdown_ev(data->multi, connc->closure_handle, conn)) {
      DEBUGF(infof(data, "[CCACHE] update events for shutdown failed, "
 ...
```

[↑ Back to docs](conncache_c_docs.md)

### `example`

```
   * If we do a shutdown for an aborted transfer, the server might think
   * it was successful otherwise (for example an ftps: upload). This is
   * ...
```

[↑ Back to docs](conncache_c_docs.md)

### `existing`

```
 * Give ownership of a connection back to the connection cache. Might
 * disconnect the oldest existing in there to make space.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `expect`

```

  /* We expect to be attached when called */
  DEBUGASSERT(data->conn == conn);
```

[↑ Back to docs](conncache_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `extracts`

```
 * This function finds the connection in the connection cache that has been
 * unused for the longest time and extracts that from the bundle.
 *
```

[↑ Back to docs](conncache_c_docs.md)


## F

### `FALSE`

```
 *
 * Pass TRUE/FALSE in the 'lock' argument depending on if the parent function
 * already holds the lock or not.
```

[↑ Back to docs](conncache_c_docs.md)

### `FIRSTSOCKET`

```

  if(!conn->connect_only && Curl_conn_is_connected(conn, FIRSTSOCKET))
    r1 = Curl_conn_shutdown(data, FIRSTSOCKET, &done1);
```

[↑ Back to docs](conncache_c_docs.md)

### `Feltzing`

```
 *
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](conncache_c_docs.md)

### `failed`

```
  /* The bundle pointer can be NULL, since this function can be called
     due to a failed connection attempt, before being added to a bundle */
  if...
```

[↑ Back to docs](conncache_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](conncache_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `filters`

```
#include "url.h"
#include "cfilters.h"
#include "progress.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `find`

```

/* creates a key to find a bundle for this connection */
static void hashkey(struct connectdata *conn, char *buf, size_t len)
```

[↑ Back to docs](conncache_c_docs.md)

### `find_bundle`

```
struct connectbundle *
Curl_conncache_find_bundle(struct Curl_easy *data,
                           struct connectdata *conn,
```

[↑ Back to docs](conncache_c_docs.md)

### `finds`

```
/*
 * This function finds the connection in the connection bundle that has been
 * unused for the longest time.
```

[↑ Back to docs](conncache_c_docs.md)

### `finished`

```
         happens during the disconnect is not stored and associated with the
         'data' handle which already just finished a transfer and it is
 ...
```

[↑ Back to docs](conncache_c_docs.md)

### `first`

```

  /* put the numbers first so that the hostname gets cut off if too long */
#ifdef USE_IPV6
```

[↑ Back to docs](conncache_c_docs.md)

### `for`

```

/* creates a key to find a bundle for this connection */
static void hashkey(struct connectdata *conn, char *buf, size_t len)
```

[↑ Back to docs](conncache_c_docs.md)

### `force`

```
  /*
   * If this connection is not marked to force-close, leave it open if there
   * are other users of it
```

[↑ Back to docs](conncache_c_docs.md)

### `found`

```

/* Return the first connection found in the cache. Used when closing all
   connections.
```

[↑ Back to docs](conncache_c_docs.md)

### `fprintf`

```

  fprintf(stderr, "=Bundle cache=\n");

```

[↑ Back to docs](conncache_c_docs.md)

### `free`

```
{
  free(bundle);
}
```

[↑ Back to docs](conncache_c_docs.md)

### `free_bundle_hash_entry`

```

static void free_bundle_hash_entry(void *freethis)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `freeing`

```
 * Disconnects the given connection. Note the connection may not be the
 * primary connection, like when freeing room in the connection cache or
 * ki...
```

[↑ Back to docs](conncache_c_docs.md)

### `freethis`

```

static void free_bundle_hash_entry(void *freethis)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `from`

```

/* Remove a connection from a bundle */
static int bundle_remove_conn(struct connectbundle *bundle,
```

[↑ Back to docs](conncache_c_docs.md)

### `ftps`

```
   * If we do a shutdown for an aborted transfer, the server might think
   * it was successful otherwise (for example an ftps: upload). This is
   * ...
```

[↑ Back to docs](conncache_c_docs.md)

### `full`

```
  if(maxconnects && Curl_conncache_size(data) > maxconnects) {
    infof(data, "Connection cache is full, closing the oldest one");

```

[↑ Back to docs](conncache_c_docs.md)

### `func`

```
    if(he->ptr == bundle) {
      /* The bundle is destroyed by the hash destructor function,
         free_bundle_hash_entry() */
```

[↑ Back to docs](conncache_c_docs.md)

### `function`

```
    if(he->ptr == bundle) {
      /* The bundle is destroyed by the hash destructor function,
         free_bundle_hash_entry() */
```

[↑ Back to docs](conncache_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](conncache_c_docs.md)


## G

### `Give`

```
/*
 * Give ownership of a connection back to the connection cache. Might
 * disconnect the oldest existing in there to make space.
```

[↑ Back to docs](conncache_c_docs.md)

### `get`

```
 #ifdef DEBUGBUILD
  if(getenv("CURL_DEBUG"))
    connc->closure_handle->set.verbose = true;
```

[↑ Back to docs](conncache_c_docs.md)

### `getenv`

```
 #ifdef DEBUGBUILD
  if(getenv("CURL_DEBUG"))
    connc->closure_handle->set.verbose = true;
```

[↑ Back to docs](conncache_c_docs.md)

### `gets`

```

  /* put the numbers first so that the hostname gets cut off if too long */
#ifdef USE_IPV6
```

[↑ Back to docs](conncache_c_docs.md)

### `given`

```
/*
 * Disconnects the given connection. Note the connection may not be the
 * primary connection, like when freeing room in the connection cache or
```

[↑ Back to docs](conncache_c_docs.md)

### `good`

```

  return 0; /* good */
}
```

[↑ Back to docs](conncache_c_docs.md)

### `goto`

```
    if(result) {
      goto unlock;
    }
```

[↑ Back to docs](conncache_c_docs.md)

### `graceful`

```

    /* Just for testing, run graceful shutdown */
#ifdef DEBUGBUILD
```

[↑ Back to docs](conncache_c_docs.md)


## H

### `HASHKEY_SIZE`

```

#define HASHKEY_SIZE 128

```

[↑ Back to docs](conncache_c_docs.md)

### `handle`

```
                                    bool *done);
static void connc_run_conn_shutdown_handler(struct Curl_easy *data,
                                 ...
```

[↑ Back to docs](conncache_c_docs.md)

### `handler`

```
                                    bool *done);
static void connc_run_conn_shutdown_handler(struct Curl_easy *data,
                                 ...
```

[↑ Back to docs](conncache_c_docs.md)

### `handlers`

```
  if(do_shutdown) {
    /* Make a last attempt to shutdown handlers and filters, if
     * not done so already. */
```

[↑ Back to docs](conncache_c_docs.md)

### `handling`

```
  if(data->multi) {
    /* Add it to the multi's conncache for shutdown handling */
    infof(data, "%s connection #%" CURL_FORMAT_CURL_OFF_T,
```

[↑ Back to docs](conncache_c_docs.md)

### `happens`

```
      /* Use the closure handle for this disconnect so that anything that
         happens during the disconnect is not stored and associated with the...
```

[↑ Back to docs](conncache_c_docs.md)

### `has`

```

static void free_bundle_hash_entry(void *freethis)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `hash`

```

static void free_bundle_hash_entry(void *freethis)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `hashkey`

```
/* creates a key to find a bundle for this connection */
static void hashkey(struct connectdata *conn, char *buf, size_t len)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](conncache_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](conncache_c_docs.md)

### `head`

```

  curr = bundle->conn_list.head;
  while(curr) {
```

[↑ Back to docs](conncache_c_docs.md)

### `held`

```

/* Returns number of connections currently held in the connection cache.
   Locks/unlocks the cache itself!
```

[↑ Back to docs](conncache_c_docs.md)

### `here`

```

   NOTE: no locking is done here as this is presumably only done when cleaning
   up a cache!
```

[↑ Back to docs](conncache_c_docs.md)

### `higher`

```
    if(!CONN_INUSE(conn)) {
      /* Set higher score for the age passed since the connection was used */
      score = Curl_timediff(now, conn->lastu...
```

[↑ Back to docs](conncache_c_docs.md)

### `highscore`

```
  struct Curl_llist_element *curr;
  timediff_t highscore = -1;
  timediff_t score;
```

[↑ Back to docs](conncache_c_docs.md)

### `holds`

```

   **NOTE**: When it returns, it holds the connection cache lock! */
struct connectbundle *
```

[↑ Back to docs](conncache_c_docs.md)

### `host`

```
{
  const char *hostname;
  long port = conn->remote_port;
```

[↑ Back to docs](conncache_c_docs.md)

### `hostcache`

```
  sigpipe_apply(data, &pipe_st);
  Curl_hostcache_clean(data, data->dns.hostcache);
  Curl_close(&data);
```

[↑ Back to docs](conncache_c_docs.md)

### `hostname`

```
{
  const char *hostname;
  long port = conn->remote_port;
```

[↑ Back to docs](conncache_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `http_negotiate`

```
#include "conncache.h"
#include "http_negotiate.h"
#include "http_ntlm.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `http_ntlm`

```
#include "http_negotiate.h"
#include "http_ntlm.h"
#include "share.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `http_proxy`

```
  if(conn->bits.httpproxy && !conn->bits.tunnel_proxy) {
    hostname = conn->http_proxy.host.name;
    port = conn->primary.remote_port;
```

[↑ Back to docs](conncache_c_docs.md)

### `httpproxy`

```
#ifndef CURL_DISABLE_PROXY
  if(conn->bits.httpproxy && !conn->bits.tunnel_proxy) {
    hostname = conn->http_proxy.host.name;
```

[↑ Back to docs](conncache_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](conncache_c_docs.md)


## I

### `INT_MAX`

```
      long l = strtol(p, NULL, 10);
      if(l > 0 && l < INT_MAX)
        timeout_ms = (int)l;
```

[↑ Back to docs](conncache_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `idle`

```
 *
 * Returns the pointer to the oldest idle connection, or NULL if none was
 * found.
```

[↑ Back to docs](conncache_c_docs.md)

### `if`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_c_docs.md)

### `ifdef`

```
  connc->closure_handle->state.internal = true;
 #ifdef DEBUGBUILD
  if(getenv("CURL_DEBUG"))
```

[↑ Back to docs](conncache_c_docs.md)

### `ifndef`

```
  DEBUGASSERT(len >= HASHKEY_SIZE);
#ifndef CURL_DISABLE_PROXY
  if(conn->bits.httpproxy && !conn->bits.tunnel_proxy) {
```

[↑ Back to docs](conncache_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `important`

```
         'data' handle which already just finished a transfer and it is
         important that details from this (unrelated) disconnect does not
    ...
```

[↑ Back to docs](conncache_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](conncache_c_docs.md)

### `infof`

```

  DEBUGF(infof(data, "Added connection %" CURL_FORMAT_CURL_OFF_T ". "
               "The cache now contains %zu members",
```

[↑ Back to docs](conncache_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `internal`

```
    return 1; /* bad */
  connc->closure_handle->state.internal = true;
 #ifdef DEBUGBUILD
```

[↑ Back to docs](conncache_c_docs.md)

### `into`

```

  /* Move all connections into the shutdown queue */
  conn = connc_find_first_connection(connc);
```

[↑ Back to docs](conncache_c_docs.md)

### `inuse`

```

      fprintf(stderr, " [%p %d]", (void *)conn, conn->inuse);
      curr = curr->next;
```

[↑ Back to docs](conncache_c_docs.md)

### `invoked`

```
   * handler belonging to the connection. Protocols like 'file:' rely on
   * being invoked to clean up their allocations in the easy handle.
   * Whe...
```

[↑ Back to docs](conncache_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](conncache_c_docs.md)

### `iter`

```
{
  struct Curl_hash_iterator iter;
  struct Curl_hash_element *he;
```

[↑ Back to docs](conncache_c_docs.md)

### `iter_locked`

```
  DEBUGF(infof(connc->closure_handle, "conncache_shutdown_discard_all"));
  DEBUGASSERT(!connc->shutdowns.iter_locked);
  connc->shutdowns.iter_locked...
```

[↑ Back to docs](conncache_c_docs.md)

### `iterates`

```

/* This function iterates the entire connection cache and calls the function
   func() with the connection pointer as the first argument and the supp...
```

[↑ Back to docs](conncache_c_docs.md)

### `itself`

```
/* Returns number of connections currently held in the connection cache.
   Locks/unlocks the cache itself!
*/
```

[↑ Back to docs](conncache_c_docs.md)


## J

### `Just`

```

    /* Just for testing, run graceful shutdown */
#ifdef DEBUGBUILD
```

[↑ Back to docs](conncache_c_docs.md)

### `just`

```
         happens during the disconnect is not stored and associated with the
         'data' handle which already just finished a transfer and it is
 ...
```

[↑ Back to docs](conncache_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `key`

```
  Curl_hash_init(&connc->hash, size, Curl_hash_str,
                 Curl_str_key_compare, free_bundle_hash_entry);
  connc->closure_handle->state.con...
```

[↑ Back to docs](conncache_c_docs.md)

### `key_len`

```
         free_bundle_hash_entry() */
      Curl_hash_delete(&connc->hash, he->key, he->key_len);
      return;
```

[↑ Back to docs](conncache_c_docs.md)

### `kill`

```
    /* This will remove the connection from the cache */
    connclose(conn, "kill all");
    Curl_conncache_remove_conn(connc->closure_handle, conn, ...
```

[↑ Back to docs](conncache_c_docs.md)

### `killing`

```
 * primary connection, like when freeing room in the connection cache or
 * killing of a dead old connection.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `know`

```
  /* treat the connection as aborted in CONNECT_ONLY situations, we do
   * not know what the APP did with it. */
  if(conn->connect_only)
```

[↑ Back to docs](conncache_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `Linus`

```
 *
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](conncache_c_docs.md)

### `Locks`

```
/* Returns number of connections currently held in the connection cache.
   Locks/unlocks the cache itself!
*/
```

[↑ Back to docs](conncache_c_docs.md)

### `Look`

```

/* Look up the bundle with all the connections to the same host this
   connectdata struct is setup to use.
```

[↑ Back to docs](conncache_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `last_data`

```
static void connc_discard_conn(struct conncache *connc,
                               struct Curl_easy *last_data,
                               str...
```

[↑ Back to docs](conncache_c_docs.md)

### `lastused`

```

  conn->lastused = Curl_now(); /* it was used up until now */
  if(maxconnects && Curl_conncache_size(data) > maxconnects) {
```

[↑ Back to docs](conncache_c_docs.md)

### `leave`

```
  /*
   * If this connection is not marked to force-close, leave it open if there
   * are other users of it
```

[↑ Back to docs](conncache_c_docs.md)

### `left`

```

    /* possible left-overs from the async name resolvers */
    Curl_resolver_cancel(data);
```

[↑ Back to docs](conncache_c_docs.md)

### `len`

```
/* creates a key to find a bundle for this connection */
static void hashkey(struct connectdata *conn, char *buf, size_t len)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `length`

```
  DEBUGF(infof(data, "[CCACHE] added #%" CURL_FORMAT_CURL_OFF_T
                     " to shutdown list of length %zu", conn->connection_id,
         ...
```

[↑ Back to docs](conncache_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](conncache_c_docs.md)

### `life`

```
 * This function MUST NOT reset state in the Curl_easy struct if that
 * is not strictly bound to the life-time of *this* particular connection.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `like`

```
   * Using the original handle is necessary for shutting down the protocol
   * handler belonging to the connection. Protocols like 'file:' rely on
  ...
```

[↑ Back to docs](conncache_c_docs.md)

### `limit`

```
    DEBUGF(infof(data, "[CCACHE] discarding oldest shutdown connection "
                       "due to limit of %ld",
                       data->mu...
```

[↑ Back to docs](conncache_c_docs.md)

### `linus`

```
 *
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](conncache_c_docs.md)

### `list`

```

  Curl_llist_init(&(*bundlep)->conn_list, NULL);
  return CURLE_OK;
```

[↑ Back to docs](conncache_c_docs.md)

### `lists`

```
   The conncache lock is still held when the callback is called. It needs it,
   so that it can safely continue traversing the lists once the callback...
```

[↑ Back to docs](conncache_c_docs.md)

### `lock`

```
/* Returns number of connections currently held in the connection cache.
   Locks/unlocks the cache itself!
*/
```

[↑ Back to docs](conncache_c_docs.md)

### `locked`

```
  DEBUGF(infof(connc->closure_handle, "conncache_shutdown_discard_all"));
  DEBUGASSERT(!connc->shutdowns.iter_locked);
  connc->shutdowns.iter_locked...
```

[↑ Back to docs](conncache_c_docs.md)

### `locking`

```

   NOTE: no locking is done here as this is presumably only done when cleaning
   up a cache!
```

[↑ Back to docs](conncache_c_docs.md)

### `locks`

```
/* Returns number of connections currently held in the connection cache.
   Locks/unlocks the cache itself!
*/
```

[↑ Back to docs](conncache_c_docs.md)

### `long`

```
  const char *hostname;
  long port = conn->remote_port;
  DEBUGASSERT(len >= HASHKEY_SIZE);
```

[↑ Back to docs](conncache_c_docs.md)

### `longer`

```
   * being invoked to clean up their allocations in the easy handle.
   * When a connection comes from the cache, the transfer is no longer
   * there...
```

[↑ Back to docs](conncache_c_docs.md)

### `longest`

```
 * This function finds the connection in the connection bundle that has been
 * unused for the longest time.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `loop`

```

   Returns 1 if the loop was aborted due to the callback's return code.

```

[↑ Back to docs](conncache_c_docs.md)


## M

### `MUST`

```
 *
 * This function MUST NOT reset state in the Curl_easy struct if that
 * is not strictly bound to the life-time of *this* particular connection.
```

[↑ Back to docs](conncache_c_docs.md)

### `Make`

```
  else {
    /* No multi available. Make a best-effort shutdown + close */
    infof(data, "closing connection #%" CURL_FORMAT_CURL_OFF_T,
```

[↑ Back to docs](conncache_c_docs.md)

### `Might`

```
/*
 * Give ownership of a connection back to the connection cache. Might
 * disconnect the oldest existing in there to make space.
```

[↑ Back to docs](conncache_c_docs.md)

### `Move`

```

  /* Move all connections to the shutdown list */
  sigpipe_init(&pipe_st);
```

[↑ Back to docs](conncache_c_docs.md)

### `made`

```
    if(conn->handler && conn->handler->disconnect) {
      /* This is set if protocol-specific cleanups should be made */
      DEBUGF(infof(data, "co...
```

[↑ Back to docs](conncache_c_docs.md)

### `make`

```
 * Give ownership of a connection back to the connection cache. Might
 * disconnect the oldest existing in there to make space.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `malloc`

```
  DEBUGASSERT(*bundlep == NULL);
  *bundlep = malloc(sizeof(struct connectbundle));
  if(!*bundlep)
```

[↑ Back to docs](conncache_c_docs.md)

### `mark`

```
  /*
   * If this connection is not marked to force-close, leave it open if there
   * are other users of it
```

[↑ Back to docs](conncache_c_docs.md)

### `marked`

```
  /*
   * If this connection is not marked to force-close, leave it open if there
   * are other users of it
```

[↑ Back to docs](conncache_c_docs.md)

### `max_shutdown_connections`

```
   * during multi processing. */
  if(data->multi && data->multi->max_shutdown_connections > 0 &&
     (data->multi->max_shutdown_connections >=
```

[↑ Back to docs](conncache_c_docs.md)

### `maxconnects`

```
{
  unsigned int maxconnects = !data->multi->maxconnects ?
    data->multi->num_easy * 4: data->multi->maxconnects;
```

[↑ Back to docs](conncache_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_c_docs.md)

### `members`

```
  DEBUGF(infof(data, "Added connection %" CURL_FORMAT_CURL_OFF_T ". "
               "The cache now contains %zu members",
               conn->connec...
```

[↑ Back to docs](conncache_c_docs.md)

### `memcpy`

```
  if(!mresult) /* Remember for next time */
    memcpy(&conn->shutdown_poll, &ps, sizeof(ps));
  return mresult;
```

[↑ Back to docs](conncache_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](conncache_c_docs.md)

### `memset`

```
     * is added to the sockets. */
    memset(&conn->shutdown_poll, 0, sizeof(conn->shutdown_poll));
    if(connc_update_shutdown_ev(data->multi, conn...
```

[↑ Back to docs](conncache_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_c_docs.md)

### `meta`

```
         important that details from this (unrelated) disconnect does not
         taint meta-data in the data handle. */
      struct conncache *conn...
```

[↑ Back to docs](conncache_c_docs.md)

### `might`

```
      /* Yes, we need to update curr before calling func(), because func()
         might decide to remove the connection */
      struct connectdata ...
```

[↑ Back to docs](conncache_c_docs.md)

### `misleading`

```

  /* We do not shutdown dead connections. The term 'dead' can be misleading
   * here, as we also mark errored connections/transfers as 'dead'.
```

[↑ Back to docs](conncache_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_c_docs.md)

### `moving`

```
    /* This will remove the connection from the cache */
    DEBUGF(infof(data, "moving connection %" CURL_FORMAT_CURL_OFF_T
                 " to shu...
```

[↑ Back to docs](conncache_c_docs.md)

### `mresult`

```
  struct easy_pollset ps;
  CURLMcode mresult;

```

[↑ Back to docs](conncache_c_docs.md)

### `msnprintf`

```
#ifdef USE_IPV6
  msnprintf(buf, len, "%u/%ld/%s", conn->scope_id, port, hostname);
#else
```

[↑ Back to docs](conncache_c_docs.md)

### `multi`

```
#include "progress.h"
#include "multiif.h"
#include "sendf.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `multi_socket`

```
    /* With an empty pollset, all previously polled sockets will be removed
     * via the multi_socket API callback. */
    memset(&ps, 0, sizeof(ps)...
```

[↑ Back to docs](conncache_c_docs.md)

### `multiif`

```
#include "progress.h"
#include "multiif.h"
#include "sendf.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `multiuse`

```
  (*bundlep)->num_connections = 0;
  (*bundlep)->multiuse = BUNDLE_UNKNOWN;

```

[↑ Back to docs](conncache_c_docs.md)

### `must`

```
  DEBUGASSERT(data);
  /* Connection must no longer be in and connection cache */
  DEBUGASSERT(!conn->bundle);
```

[↑ Back to docs](conncache_c_docs.md)


## N

### `NEGOTIATE`

```

    /* Cleanup NEGOTIATE connection-related data */
    Curl_http_auth_cleanup_negotiate(conn);
```

[↑ Back to docs](conncache_c_docs.md)

### `NOT`

```

   **NOTE**: When it returns, it holds the connection cache lock! */
struct connectbundle *
```

[↑ Back to docs](conncache_c_docs.md)

### `NOTE`

```

   **NOTE**: When it returns, it holds the connection cache lock! */
struct connectbundle *
```

[↑ Back to docs](conncache_c_docs.md)

### `NTLM`

```

    /* Cleanup NTLM connection-related data */
    Curl_http_auth_cleanup_ntlm(conn);
```

[↑ Back to docs](conncache_c_docs.md)

### `NULL`

```
{
  DEBUGASSERT(*bundlep == NULL);
  *bundlep = malloc(sizeof(struct connectbundle));
```

[↑ Back to docs](conncache_c_docs.md)

### `NUM_POLLS_ON_STACK`

```

#define NUM_POLLS_ON_STACK 10

```

[↑ Back to docs](conncache_c_docs.md)

### `Nielsen`

```
 *
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](conncache_c_docs.md)

### `Not`

```
    else {
      /* Not done, when does this connection time out? */
      if(!nowp) {
```

[↑ Back to docs](conncache_c_docs.md)

### `Note`

```
/*
 * Disconnects the given connection. Note the connection may not be the
 * primary connection, like when freeing room in the connection cache or
```

[↑ Back to docs](conncache_c_docs.md)

### `name`

```
{
  const char *hostname;
  long port = conn->remote_port;
```

[↑ Back to docs](conncache_c_docs.md)

### `necessary`

```
   * or does not allow connection reuse.
   * Using the original handle is necessary for shutting down the protocol
   * handler belonging to the conn...
```

[↑ Back to docs](conncache_c_docs.md)

### `need`

```

   The conncache lock is still held when the callback is called. It needs it,
   so that it can safely continue traversing the lists once the callbac...
```

[↑ Back to docs](conncache_c_docs.md)

### `needs`

```

   The conncache lock is still held when the callback is called. It needs it,
   so that it can safely continue traversing the lists once the callbac...
```

[↑ Back to docs](conncache_c_docs.md)

### `new`

```
{
  /* allocate a new easy handle to use when closing cached connections */
  connc->closure_handle = curl_easy_init();
```

[↑ Back to docs](conncache_c_docs.md)

### `next`

```
    }
    curr = curr->next;
  }
```

[↑ Back to docs](conncache_c_docs.md)

### `next_connection_id`

```
  bundle_add_conn(bundle, conn);
  conn->connection_id = connc->next_connection_id++;
  connc->num_conn++;
```

[↑ Back to docs](conncache_c_docs.md)

### `next_from_now_ms`

```
  struct curltime now;
  timediff_t next_from_now_ms = 0, ms;
  bool done;
```

[↑ Back to docs](conncache_c_docs.md)

### `nicking`

```
  if(conn_candidate) {
    /* remove it to prevent another thread from nicking it */
    bundle_remove_conn(bundle, conn_candidate);
```

[↑ Back to docs](conncache_c_docs.md)

### `non`

```
 *
 * Returns the pointer to the oldest idle connection, or NULL if none was
 * found.
```

[↑ Back to docs](conncache_c_docs.md)

### `none`

```
 *
 * Returns the pointer to the oldest idle connection, or NULL if none was
 * found.
```

[↑ Back to docs](conncache_c_docs.md)

### `not`

```
 * Pass TRUE/FALSE in the 'lock' argument depending on if the parent function
 * already holds the lock or not.
 */
```

[↑ Back to docs](conncache_c_docs.md)

### `nothing`

```

    /* wait for activity, timeout or "nothing" */
    timespent = Curl_timediff(Curl_now(), started);
```

[↑ Back to docs](conncache_c_docs.md)

### `now`

```
  DEBUGF(infof(data, "Added connection %" CURL_FORMAT_CURL_OFF_T ". "
               "The cache now contains %zu members",
               conn->connec...
```

[↑ Back to docs](conncache_c_docs.md)

### `nowp`

```
  struct connectdata *conn;
  struct curltime *nowp = NULL;
  struct curltime now;
```

[↑ Back to docs](conncache_c_docs.md)

### `num`

```

  (*bundlep)->num_connections = 0;
  (*bundlep)->multiuse = BUNDLE_UNKNOWN;
```

[↑ Back to docs](conncache_c_docs.md)

### `num_conn`

```

  (*bundlep)->num_connections = 0;
  (*bundlep)->multiuse = BUNDLE_UNKNOWN;
```

[↑ Back to docs](conncache_c_docs.md)

### `num_connections`

```

  (*bundlep)->num_connections = 0;
  (*bundlep)->multiuse = BUNDLE_UNKNOWN;
```

[↑ Back to docs](conncache_c_docs.md)

### `num_easy`

```
  unsigned int maxconnects = !data->multi->maxconnects ?
    data->multi->num_easy * 4: data->multi->maxconnects;
  struct connectdata *conn_candidate...
```

[↑ Back to docs](conncache_c_docs.md)

### `number`

```

  /* put the numbers first so that the hostname gets cut off if too long */
#ifdef USE_IPV6
```

[↑ Back to docs](conncache_c_docs.md)

### `numbers`

```

  /* put the numbers first so that the hostname gets cut off if too long */
#ifdef USE_IPV6
```

[↑ Back to docs](conncache_c_docs.md)


## O

### `object`

```
/*
 * Removes the connectdata object from the connection cache, but the transfer
 * still owns this connection.
```

[↑ Back to docs](conncache_c_docs.md)

### `off`

```

  /* put the numbers first so that the hostname gets cut off if too long */
#ifdef USE_IPV6
```

[↑ Back to docs](conncache_c_docs.md)

### `often`

```
 * A connection needs an easy handle when closing down. We support this passed
 * in separately since the connection to get closed here is often alrea...
```

[↑ Back to docs](conncache_c_docs.md)

### `old`

```

   **NOTE**: When it returns, it holds the connection cache lock! */
struct connectbundle *
```

[↑ Back to docs](conncache_c_docs.md)

### `oldest`

```
 * Give ownership of a connection back to the connection cache. Might
 * disconnect the oldest existing in there to make space.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `once`

```
   The conncache lock is still held when the callback is called. It needs it,
   so that it can safely continue traversing the lists once the callback...
```

[↑ Back to docs](conncache_c_docs.md)

### `one`

```
                                    struct connectdata *conn,
                                    bool *done);
static void connc_run_conn_shutdown_han...
```

[↑ Back to docs](conncache_c_docs.md)

### `only`

```

   NOTE: no locking is done here as this is presumably only done when cleaning
   up a cache!
```

[↑ Back to docs](conncache_c_docs.md)

### `open`

```
  /*
   * If this connection is not marked to force-close, leave it open if there
   * are other users of it
```

[↑ Back to docs](conncache_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](conncache_c_docs.md)

### `original`

```
   * or does not allow connection reuse.
   * Using the original handle is necessary for shutting down the protocol
   * handler belonging to the conn...
```

[↑ Back to docs](conncache_c_docs.md)

### `other`

```
   func() with the connection pointer as the first argument and the supplied
   'param' argument as the other.

```

[↑ Back to docs](conncache_c_docs.md)

### `otherwise`

```
   * If we do a shutdown for an aborted transfer, the server might think
   * it was successful otherwise (for example an ftps: upload). This is
   * ...
```

[↑ Back to docs](conncache_c_docs.md)

### `our`

```

  /* Add the connection to our shutdown list for non-blocking shutdown
   * during multi processing. */
```

[↑ Back to docs](conncache_c_docs.md)

### `out`

```
                                          struct connectdata *conn);
static void connc_shutdown_all(struct conncache *connc, int timeout_ms);

```

[↑ Back to docs](conncache_c_docs.md)

### `overs`

```

    /* possible left-overs from the async name resolvers */
    Curl_resolver_cancel(data);
```

[↑ Back to docs](conncache_c_docs.md)

### `own`

```
                             struct conncache *connc,
                             bool do_shutdown);
static void connc_run_conn_shutdown(struct Curl_...
```

[↑ Back to docs](conncache_c_docs.md)

### `ownership`

```
/*
 * Give ownership of a connection back to the connection cache. Might
 * disconnect the oldest existing in there to make space.
```

[↑ Back to docs](conncache_c_docs.md)

### `owns`

```
  connc->multi = multi;
  Curl_llist_init(&connc->shutdowns.conn_list, NULL);

```

[↑ Back to docs](conncache_c_docs.md)


## P

### `Pass`

```
 *
 * Pass TRUE/FALSE in the 'lock' argument depending on if the parent function
 * already holds the lock or not.
```

[↑ Back to docs](conncache_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](conncache_c_docs.md)

### `Protocols`

```
   * Using the original handle is necessary for shutting down the protocol
   * handler belonging to the connection. Protocols like 'file:' rely on
  ...
```

[↑ Back to docs](conncache_c_docs.md)

### `param`

```
   func() with the connection pointer as the first argument and the supplied
   'param' argument as the other.

```

[↑ Back to docs](conncache_c_docs.md)

### `parent`

```
 *
 * Pass TRUE/FALSE in the 'lock' argument depending on if the parent function
 * already holds the lock or not.
```

[↑ Back to docs](conncache_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](conncache_c_docs.md)

### `particular`

```
 * This function MUST NOT reset state in the Curl_easy struct if that
 * is not strictly bound to the life-time of *this* particular connection.
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `passed`

```
    if(!CONN_INUSE(conn)) {
      /* Set higher score for the age passed since the connection was used */
      score = Curl_timediff(now, conn->lastu...
```

[↑ Back to docs](conncache_c_docs.md)

### `perform`

```

static void connc_perform(struct conncache *connc)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](conncache_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](conncache_c_docs.md)

### `pfds`

```
CURLcode Curl_conncache_add_pollfds(struct conncache *connc,
                                    struct curl_pollfds *cpfds)
{
```

[↑ Back to docs](conncache_c_docs.md)

### `pipe_st`

```
  int timeout_ms = 0;
  SIGPIPE_VARIABLE(pipe_st);

```

[↑ Back to docs](conncache_c_docs.md)

### `pointer`

```

  /* The bundle pointer can be NULL, since this function can be called
     due to a failed connection attempt, before being added to a bundle */
```

[↑ Back to docs](conncache_c_docs.md)

### `polled`

```
    struct easy_pollset ps;
    /* With an empty pollset, all previously polled sockets will be removed
     * via the multi_socket API callback. */
```

[↑ Back to docs](conncache_c_docs.md)

### `pollfd`

```

CURLcode Curl_conncache_add_pollfds(struct conncache *connc,
                                    struct curl_pollfds *cpfds)
```

[↑ Back to docs](conncache_c_docs.md)


## R

### `Remember`

```

  if(!mresult) /* Remember for next time */
    memcpy(&conn->shutdown_poll, &ps, sizeof(ps));
```

[↑ Back to docs](conncache_c_docs.md)

### `Remove`

```

/* Remove a connection from a bundle */
static int bundle_remove_conn(struct connectbundle *bundle,
```

[↑ Back to docs](conncache_c_docs.md)

### `Removes`

```
/*
 * Removes the connectdata object from the connection cache, but the transfer
 * still owns this connection.
```

[↑ Back to docs](conncache_c_docs.md)

### `Return`

```

/* Returns number of connections currently held in the connection cache.
   Locks/unlocks the cache itself!
```

[↑ Back to docs](conncache_c_docs.md)

### `Returns`

```

/* Returns number of connections currently held in the connection cache.
   Locks/unlocks the cache itself!
```

[↑ Back to docs](conncache_c_docs.md)


## S

### `SECONDARYSOCKET`

```

  if(!conn->connect_only && Curl_conn_is_connected(conn, SECONDARYSOCKET))
    r2 = Curl_conn_shutdown(data, SECONDARYSOCKET, &done2);
```

[↑ Back to docs](conncache_c_docs.md)

### `SIGPIPE_VARIABLE`

```
  int timeout_ms = 0;
  SIGPIPE_VARIABLE(pipe_st);

```

[↑ Back to docs](conncache_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](conncache_c_docs.md)

### `Set`

```
    if(!CONN_INUSE(conn)) {
      /* Set higher score for the age passed since the connection was used */
      score = Curl_timediff(now, conn->lastu...
```

[↑ Back to docs](conncache_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](conncache_c_docs.md)

### `Start`

```
    DEBUGASSERT(connc == &data->multi->conn_cache);
    /* Start with an empty shutdown pollset, so out internal closure handle
     * is added to the...
```

[↑ Back to docs](conncache_c_docs.md)

### `Stenberg`

```
 * Copyright (C) Linus Nielsen Feltzing, <linus@haxx.se>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](conncache_c_docs.md)


## T

### `TRUE`

```
 *
 * Pass TRUE/FALSE in the 'lock' argument depending on if the parent function
 * already holds the lock or not.
```

[↑ Back to docs](conncache_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](conncache_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](conncache_c_docs.md)


## U

### `USE_IPV6`

```
  /* put the numbers first so that the hostname gets cut off if too long */
#ifdef USE_IPV6
  msnprintf(buf, len, "%u/%ld/%s", conn->scope_id, port, h...
```

[↑ Back to docs](conncache_c_docs.md)

### `Use`

```

/* Return the first connection found in the cache. Used when closing all
   connections.
```

[↑ Back to docs](conncache_c_docs.md)

### `Used`

```

/* Return the first connection found in the cache. Used when closing all
   connections.
```

[↑ Back to docs](conncache_c_docs.md)

### `Useful`

```
#if 0
/* Useful for debugging the connection cache */
void Curl_conncache_print(struct conncache *connc)
```

[↑ Back to docs](conncache_c_docs.md)

### `Using`

```
   * or does not allow connection reuse.
   * Using the original handle is necessary for shutting down the protocol
   * handler belonging to the conn...
```

[↑ Back to docs](conncache_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](conncache_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](conncache_c_docs.md)

### `When`

```

   **NOTE**: When it returns, it holds the connection cache lock! */
struct connectbundle *
```

[↑ Back to docs](conncache_c_docs.md)

### `With`

```
    struct easy_pollset ps;
    /* With an empty pollset, all previously polled sockets will be removed
     * via the multi_socket API callback. */
```

[↑ Back to docs](conncache_c_docs.md)


## Y

### `Yes`

```
    while(curr) {
      /* Yes, we need to update curr before calling func(), because func()
         might decide to remove the connection */
```

[↑ Back to docs](conncache_c_docs.md)

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](conncache_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
