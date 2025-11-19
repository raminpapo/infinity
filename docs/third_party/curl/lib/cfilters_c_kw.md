# Keywords Index: cfilters.c

**Source:** `third_party/curl/lib/cfilters.c`
**Total Keywords:** 473

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cfilters_c_docs.md)

### `ARRAYSIZE`

```

#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
```

[↑ Back to docs](cfilters_c_docs.md)

### `Allow`

```
  {
    /* Allow debug builds to override this logic to force short sends
    */
```

[↑ Back to docs](cfilters_c_docs.md)

### `above`

```
        else
          /* is READ, since we checked MASK_RW above */
          Curl_pollset_add_in(data, ps, socks[i]);
```

[↑ Back to docs](cfilters_c_docs.md)

### `absence`

```
    cf->next->cft->is_alive(cf->next, data, input_pending) :
    FALSE; /* pessimistic in absence of data */
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `accurate`

```
     * purposes. We hand out the defaults, however this is not always
     * accurate, as the connection might be tunneled, etc. But all that
     * s...
```

[↑ Back to docs](cfilters_c_docs.md)

### `actions`

```
    short events = 0;
    if(ps.actions[i] & CURL_POLL_IN) {
      events |= POLLIN;
```

[↑ Back to docs](cfilters_c_docs.md)

### `add_flags`

```
                       struct easy_pollset *ps, curl_socket_t sock,
                       int add_flags, int remove_flags)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `added`

```
  conn->cfilter[index] = cf;
  CURL_TRC_CF(data, cf, "added");
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `adjust`

```

void Curl_cf_def_adjust_pollset(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](cfilters_c_docs.md)

### `adjust_pollset`

```

void Curl_cf_def_adjust_pollset(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](cfilters_c_docs.md)

### `all`

```
      /* prevent destroying filter to mess with its sub-chain, since
       * we have the reference now and will call destroy on it.
       */
```

[↑ Back to docs](cfilters_c_docs.md)

### `already`

```
  DEBUGASSERT(data->conn);
  /* Get the first connected filter that is not shut down already. */
  cf = data->conn->cfilter[sockindex];
```

[↑ Back to docs](cfilters_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `altsize`

```
    if(p) {
      size_t altsize = (size_t)strtoul(p, NULL, 10);
      if(altsize)
```

[↑ Back to docs](cfilters_c_docs.md)

### `always`

```
                              struct Curl_easy *data,
                              bool destroy_always)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_c_docs.md)

### `any`

```
{
  /* Get the lowest not-connected filter, if there are any */
  while(cf && !cf->connected && cf->next && !cf->next->connected)
```

[↑ Back to docs](cfilters_c_docs.md)

### `appconnected`

```
    struct curltime connected;
    struct curltime appconnected;

```

[↑ Back to docs](cfilters_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cfilters_c_docs.md)

### `arg1`

```
                                struct Curl_easy *data,
                                int event, int arg1, void *arg2)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `arg2`

```
                                struct Curl_easy *data,
                                int event, int arg1, void *arg2)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `ask`

```
  else {
    /* Some filter ask during shutdown for this, mainly for debugging
     * purposes. We hand out the defaults, however this is not always
```

[↑ Back to docs](cfilters_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_c_docs.md)


## B

### `But`

```
     * purposes. We hand out the defaults, however this is not always
     * accurate, as the connection might be tunneled, etc. But all that
     * s...
```

[↑ Back to docs](cfilters_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cfilters_c_docs.md)

### `before`

```
 * Notify connection filters that the transfer represented by `data`
 * is finished - eventually premature, e.g. before being complete.
 */
```

[↑ Back to docs](cfilters_c_docs.md)

### `being`

```
  DEBUGASSERT(data->conn);
  /* it is valid to call that without filters being present */
  cf = data->conn->cfilter[index];
```

[↑ Back to docs](cfilters_c_docs.md)

### `bitmap`

```
static void ps_add(struct Curl_easy *data, struct easy_pollset *ps,
                   int bitmap, curl_socket_t *socks)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `bits`

```
  struct Curl_cfilter *cf = conn->cfilter[FIRSTSOCKET];
  return cf && !cf->conn->bits.close &&
         cf->cft->is_alive(cf, data, input_pending);
```

[↑ Back to docs](cfilters_c_docs.md)

### `blen`

```
CURLcode Curl_conn_recv(struct Curl_easy *data, int sockindex,
                        char *buf, size_t blen, ssize_t *n)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `blocking`

```
                              struct Curl_easy *data,
                              bool blocking, bool *done)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `bool`

```
CURLcode Curl_cf_def_shutdown(struct Curl_cfilter *cf,
                              struct Curl_easy *data, bool *done)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `break`

```
      found = TRUE;
      break;
    }
```

[↑ Back to docs](cfilters_c_docs.md)

### `buf`

```
ssize_t  Curl_cf_def_send(struct Curl_cfilter *cf, struct Curl_easy *data,
                          const void *buf, size_t len, CURLcode *err)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `builds`

```
  {
    /* Allow debug builds to override this logic to force short sends
    */
```

[↑ Back to docs](cfilters_c_docs.md)


## C

### `CF_CTRL_CONN_INFO_UPDATE`

```
{
  cf_cntrl_all(conn, data, TRUE, CF_CTRL_CONN_INFO_UPDATE, 0, NULL);
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `CF_CTRL_DATA_ATTACH`

```
{
  cf_cntrl_all(conn, data, TRUE, CF_CTRL_DATA_ATTACH, 0, NULL);
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `CF_CTRL_DATA_DETACH`

```
{
  cf_cntrl_all(conn, data, TRUE, CF_CTRL_DATA_DETACH, 0, NULL);
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `CF_CTRL_DATA_DONE`

```
{
  cf_cntrl_all(data->conn, data, TRUE, CF_CTRL_DATA_DONE_SEND, 0, NULL);
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `CF_CTRL_DATA_DONE_SEND`

```
{
  cf_cntrl_all(data->conn, data, TRUE, CF_CTRL_DATA_DONE_SEND, 0, NULL);
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `CF_CTRL_DATA_IDLE`

```
  return cf_cntrl_all(data->conn, data, FALSE,
                      CF_CTRL_DATA_IDLE, 0, NULL);
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `CF_CTRL_DATA_PAUSE`

```
  return cf_cntrl_all(data->conn, data, FALSE,
                      CF_CTRL_DATA_PAUSE, do_pause, NULL);
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `CF_CTRL_DATA_SETUP`

```
  return cf_cntrl_all(data->conn, data, FALSE,
                      CF_CTRL_DATA_SETUP, 0, NULL);
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `CF_CTRL_FORGET_SOCKET`

```
      (void)Curl_conn_cf_cntrl(cf, data, TRUE,
                               CF_CTRL_FORGET_SOCKET, 0, NULL);
    fake_sclose(data->conn->sock[sockin...
```

[↑ Back to docs](cfilters_c_docs.md)

### `CF_QUERY_MAX_CONCURRENT`

```
  struct Curl_cfilter *cf = conn->cfilter[sockindex];
  result = cf? cf->cft->query(cf, data, CF_QUERY_MAX_CONCURRENT,
                              &...
```

[↑ Back to docs](cfilters_c_docs.md)

### `CF_QUERY_SOCKET`

```
  curl_socket_t sock;
  if(cf && !cf->cft->query(cf, data, CF_QUERY_SOCKET, NULL, &sock))
    return sock;
```

[↑ Back to docs](cfilters_c_docs.md)

### `CF_QUERY_STREAM_ERROR`

```
  struct Curl_cfilter *cf = conn->cfilter[sockindex];
  result = cf? cf->cft->query(cf, data, CF_QUERY_STREAM_ERROR,
                              &n,...
```

[↑ Back to docs](cfilters_c_docs.md)

### `CF_QUERY_TIMER_APPCONNECT`

```
    memset(&appconnected, 0, sizeof(appconnected));
    cf->cft->query(cf, data, CF_QUERY_TIMER_APPCONNECT, NULL, &appconnected);
    if(appconnected....
```

[↑ Back to docs](cfilters_c_docs.md)

### `CF_QUERY_TIMER_CONNECT`

```
    memset(&connected, 0, sizeof(connected));
    cf->cft->query(cf, data, CF_QUERY_TIMER_CONNECT, NULL, &connected);
    if(connected.tv_sec || conne...
```

[↑ Back to docs](cfilters_c_docs.md)

### `CF_TYPE_IP_CONNECT`

```
      return TRUE;
    if(cf->cft->flags & CF_TYPE_IP_CONNECT)
      return FALSE;
```

[↑ Back to docs](cfilters_c_docs.md)

### `CF_TYPE_MULTIPLEX`

```
  for(; cf; cf = cf->next) {
    if(cf->cft->flags & CF_TYPE_MULTIPLEX)
      return TRUE;
```

[↑ Back to docs](cfilters_c_docs.md)

### `CF_TYPE_SSL`

```
  for(; cf; cf = cf->next) {
    if(cf->cft->flags & CF_TYPE_SSL)
      return TRUE;
```

[↑ Back to docs](cfilters_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cfilters_c_docs.md)

### `CURLE_FAILED_INIT`

```
  failf(data, "recv: no filter connected");
  *code = CURLE_FAILED_INIT;
  return -1;
```

[↑ Back to docs](cfilters_c_docs.md)

### `CURLE_OK`

```
  *done = TRUE;
  return CURLE_OK;
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
      failf(data, "SSL shutdown timeout");
      return CURLE_OPERATION_TIMEDOUT;
    }
```

[↑ Back to docs](cfilters_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  struct Curl_cfilter *cf;
  CURLcode result = CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](cfilters_c_docs.md)

### `CURLE_RECV_ERROR`

```
    cf->next->cft->do_send(cf->next, data, buf, len, err) :
    CURLE_RECV_ERROR;
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `CURLE_SEND_ERROR`

```
    cf->next->cft->do_recv(cf->next, data, buf, len, err) :
    CURLE_SEND_ERROR;
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
    cf->next->cft->query(cf->next, data, query, pres1, pres2) :
    CURLE_UNKNOWN_OPTION;
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `CURLMIN`

```
      if(altsize)
        blen = CURLMIN(blen, altsize);
    }
```

[↑ Back to docs](cfilters_c_docs.md)

### `CURL_POLL_IN`

```
    short events = 0;
    if(ps.actions[i] & CURL_POLL_IN) {
      events |= POLLIN;
```

[↑ Back to docs](cfilters_c_docs.md)

### `CURL_POLL_OUT`

```
    }
    if(ps.actions[i] & CURL_POLL_OUT) {
      events |= POLLOUT;
```

[↑ Back to docs](cfilters_c_docs.md)

### `CURL_SMALLSENDS`

```
    */
    char *p = getenv("CURL_SMALLSENDS");
    if(p) {
```

[↑ Back to docs](cfilters_c_docs.md)

### `CURL_SOCKET_BAD`

```
    return sock;
  return CURL_SOCKET_BAD;
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `CURL_TRC_CF`

```
      if(result) {
        CURL_TRC_CF(data, cf, "shut down failed with %d", result);
        return result;
```

[↑ Back to docs](cfilters_c_docs.md)

### `CURLcode`

```

CURLcode Curl_cf_def_shutdown(struct Curl_cfilter *cf,
                              struct Curl_easy *data, bool *done)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_cf_create`

```

CURLcode Curl_cf_create(struct Curl_cfilter **pcf,
                        const struct Curl_cftype *cft,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_cf_def_adjust_pollset`

```

void Curl_cf_def_adjust_pollset(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_cf_def_close`

```
/* used by unit2600.c */
void Curl_cf_def_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_cf_def_cntrl`

```

CURLcode Curl_cf_def_cntrl(struct Curl_cfilter *cf,
                                struct Curl_easy *data,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_cf_def_conn_is_alive`

```

bool Curl_cf_def_conn_is_alive(struct Curl_cfilter *cf,
                               struct Curl_easy *data,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_cf_def_conn_keep_alive`

```

CURLcode Curl_cf_def_conn_keep_alive(struct Curl_cfilter *cf,
                                     struct Curl_easy *data)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_cf_def_data_pending`

```

bool Curl_cf_def_data_pending(struct Curl_cfilter *cf,
                              const struct Curl_easy *data)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_cf_def_get_host`

```

void Curl_cf_def_get_host(struct Curl_cfilter *cf, struct Curl_easy *data,
                          const char **phost, const char **pdisplay_host,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_cf_def_query`

```

CURLcode Curl_cf_def_query(struct Curl_cfilter *cf,
                           struct Curl_easy *data,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_cf_def_recv`

```

ssize_t  Curl_cf_def_recv(struct Curl_cfilter *cf, struct Curl_easy *data,
                          char *buf, size_t len, CURLcode *err)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_cf_def_send`

```

ssize_t  Curl_cf_def_send(struct Curl_cfilter *cf, struct Curl_easy *data,
                          const void *buf, size_t len, CURLcode *err)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_cf_def_shutdown`

```

CURLcode Curl_cf_def_shutdown(struct Curl_cfilter *cf,
                              struct Curl_easy *data, bool *done)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_cf_recv`

```

ssize_t Curl_cf_recv(struct Curl_easy *data, int num, char *buf,
                     size_t len, CURLcode *code)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_cf_send`

```

ssize_t Curl_cf_send(struct Curl_easy *data, int num,
                     const void *mem, size_t len, CURLcode *code)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_cfilter`

```
/* used by unit2600.c */
void Curl_cf_def_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_cftype`

```
CURLcode Curl_cf_create(struct Curl_cfilter **pcf,
                        const struct Curl_cftype *cft,
                        void *ctx)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_adjust_pollset`

```

void Curl_conn_adjust_pollset(struct Curl_easy *data,
                               struct easy_pollset *ps)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_cf_add`

```

void Curl_conn_cf_add(struct Curl_easy *data,
                      struct connectdata *conn,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_cf_adjust_pollset`

```

void Curl_conn_cf_adjust_pollset(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_cf_close`

```

void Curl_conn_cf_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_cf_cntrl`

```

CURLcode Curl_conn_cf_cntrl(struct Curl_cfilter *cf,
                            struct Curl_easy *data,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_cf_connect`

```

CURLcode Curl_conn_cf_connect(struct Curl_cfilter *cf,
                              struct Curl_easy *data,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_cf_discard_all`

```

void Curl_conn_cf_discard_all(struct Curl_easy *data,
                              struct connectdata *conn, int index)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_cf_discard_chain`

```

void Curl_conn_cf_discard_chain(struct Curl_cfilter **pcf,
                                struct Curl_easy *data)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_cf_discard_sub`

```

bool Curl_conn_cf_discard_sub(struct Curl_cfilter *cf,
                              struct Curl_cfilter *discard,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_cf_get_socket`

```

curl_socket_t Curl_conn_cf_get_socket(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_cf_insert_after`

```

void Curl_conn_cf_insert_after(struct Curl_cfilter *cf_at,
                               struct Curl_cfilter *cf_new)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_cf_is_ssl`

```

bool Curl_conn_cf_is_ssl(struct Curl_cfilter *cf)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_cf_poll`

```

int Curl_conn_cf_poll(struct Curl_cfilter *cf,
                      struct Curl_easy *data,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_cf_recv`

```

ssize_t Curl_conn_cf_recv(struct Curl_cfilter *cf, struct Curl_easy *data,
                          char *buf, size_t len, CURLcode *err)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_cf_send`

```

ssize_t Curl_conn_cf_send(struct Curl_cfilter *cf, struct Curl_easy *data,
                          const void *buf, size_t len, CURLcode *err)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_close`

```

void Curl_conn_close(struct Curl_easy *data, int index)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_connect`

```

CURLcode Curl_conn_connect(struct Curl_easy *data,
                           int sockindex,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_data_pending`

```

bool Curl_conn_data_pending(struct Curl_easy *data, int sockindex)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_ev_data_attach`

```

void Curl_conn_ev_data_attach(struct connectdata *conn,
                              struct Curl_easy *data)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_ev_data_detach`

```

void Curl_conn_ev_data_detach(struct connectdata *conn,
                              struct Curl_easy *data)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_ev_data_done`

```
 */
void Curl_conn_ev_data_done_send(struct Curl_easy *data)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_ev_data_done_send`

```
 */
void Curl_conn_ev_data_done_send(struct Curl_easy *data)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_ev_data_idle`

```

CURLcode Curl_conn_ev_data_idle(struct Curl_easy *data)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_ev_data_pause`

```

CURLcode Curl_conn_ev_data_pause(struct Curl_easy *data, bool do_pause)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_ev_data_setup`

```

CURLcode Curl_conn_ev_data_setup(struct Curl_easy *data)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_ev_update_info`

```
    if(!result && *done) {
      Curl_conn_ev_update_info(data, data->conn);
      conn_report_connect_stats(data, data->conn);
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_forget_socket`

```

void Curl_conn_forget_socket(struct Curl_easy *data, int sockindex)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_get_host`

```

void Curl_conn_get_host(struct Curl_easy *data, int sockindex,
                        const char **phost, const char **pdisplay_host,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_get_max_concurrent`

```

size_t Curl_conn_get_max_concurrent(struct Curl_easy *data,
                                     struct connectdata *conn,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_get_socket`

```

curl_socket_t Curl_conn_get_socket(struct Curl_easy *data, int sockindex)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_get_stream_error`

```

int Curl_conn_get_stream_error(struct Curl_easy *data,
                               struct connectdata *conn,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_is_alive`

```

bool Curl_conn_is_alive(struct Curl_easy *data, struct connectdata *conn,
                        bool *input_pending)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_is_connected`

```

bool Curl_conn_is_connected(struct connectdata *conn, int sockindex)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_is_ip_connected`

```

bool Curl_conn_is_ip_connected(struct Curl_easy *data, int sockindex)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_is_multiplex`

```

bool Curl_conn_is_multiplex(struct connectdata *conn, int sockindex)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_is_ssl`

```

bool Curl_conn_is_ssl(struct connectdata *conn, int sockindex)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_keep_alive`

```

CURLcode Curl_conn_keep_alive(struct Curl_easy *data,
                              struct connectdata *conn,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_recv`

```

CURLcode Curl_conn_recv(struct Curl_easy *data, int sockindex,
                        char *buf, size_t blen, ssize_t *n)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_send`

```

CURLcode Curl_conn_send(struct Curl_easy *data, int sockindex,
                        const void *buf, size_t blen,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_shutdown`

```

CURLcode Curl_conn_shutdown(struct Curl_easy *data, int sockindex, bool *done)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_conn_sockindex`

```

int Curl_conn_sockindex(struct Curl_easy *data, curl_socket_t sockfd)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_easy`

```
/* used by unit2600.c */
void Curl_cf_def_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_now`

```
  *done = FALSE;
  now = Curl_now();
  if(!Curl_shutdown_started(data, sockindex)) {
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_pgrsTimeWas`

```
    if(connected.tv_sec || connected.tv_usec)
      Curl_pgrsTimeWas(data, TIMER_CONNECT, connected);

```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_poll`

```
    DEBUGF(infof(data, "no sockets to poll!"));
  return Curl_poll(pfds, npfds, timeout_ms);
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_pollset_add_in`

```
        if(bitmap & GETSOCK_WRITESOCK(i))
          Curl_pollset_add_inout(data, ps, socks[i]);
        else
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_pollset_add_inout`

```
        if(bitmap & GETSOCK_WRITESOCK(i))
          Curl_pollset_add_inout(data, ps, socks[i]);
        else
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_pollset_add_out`

```
      else
        Curl_pollset_add_out(data, ps, socks[i]);
    }
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_pollset_add_socks`

```

void Curl_pollset_add_socks(struct Curl_easy *data,
                            struct easy_pollset *ps,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_pollset_change`

```
 */
void Curl_pollset_change(struct Curl_easy *data,
                       struct easy_pollset *ps, curl_socket_t sock,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_pollset_check`

```

void Curl_pollset_check(struct Curl_easy *data,
                        struct easy_pollset *ps, curl_socket_t sock,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_pollset_reset`

```

void Curl_pollset_reset(struct Curl_easy *data,
                        struct easy_pollset *ps)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_pollset_set`

```

void Curl_pollset_set(struct Curl_easy *data,
                      struct easy_pollset *ps, curl_socket_t sock,
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_safefree`

```
#include "connect.h"
#include "url.h" /* for Curl_safefree() */
#include "sendf.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_shutdown_clear`

```
  }
  Curl_shutdown_clear(data, index);
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_shutdown_start`

```
  now = Curl_now();
  if(!Curl_shutdown_started(data, sockindex)) {
    DEBUGF(infof(data, "shutdown start on%s connection",
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_shutdown_started`

```
  now = Curl_now();
  if(!Curl_shutdown_started(data, sockindex)) {
    DEBUGF(infof(data, "shutdown start on%s connection",
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_shutdown_timeleft`

```
  else {
    timeout_ms = Curl_shutdown_timeleft(data->conn, sockindex, &now);
    if(timeout_ms < 0) {
```

[↑ Back to docs](cfilters_c_docs.md)

### `Curl_sockaddr_storage`

```
#include "sendf.h"
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
#include "multiif.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `call`

```
      /* prevent destroying filter to mess with its sub-chain, since
       * we have the reference now and will call destroy on it.
       */
```

[↑ Back to docs](cfilters_c_docs.md)

### `called`

```
  /* From there on, give all filters a chance to adjust the pollset.
   * Lower filters are called later, so they may override */
  while(cf) {
```

[↑ Back to docs](cfilters_c_docs.md)

### `calloc`

```
  DEBUGASSERT(cft);
  cf = calloc(1, sizeof(*cf));
  if(!cf)
```

[↑ Back to docs](cfilters_c_docs.md)

### `cf_at`

```

void Curl_conn_cf_insert_after(struct Curl_cfilter *cf_at,
                               struct Curl_cfilter *cf_new)
```

[↑ Back to docs](cfilters_c_docs.md)

### `cf_cntrl_all`

```

static CURLcode cf_cntrl_all(struct connectdata *conn,
                             struct Curl_easy *data,
```

[↑ Back to docs](cfilters_c_docs.md)

### `cf_new`

```
void Curl_conn_cf_insert_after(struct Curl_cfilter *cf_at,
                               struct Curl_cfilter *cf_new)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `cfdone`

```
    if(!cf->shutdown) {
      bool cfdone = FALSE;
      result = cf->cft->do_shutdown(cf, data, &cfdone);
```

[↑ Back to docs](cfilters_c_docs.md)

### `cfilter`

```
#include "strerror.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `cfilters`

```
#include "strerror.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `cfn`

```
{
  struct Curl_cfilter *cfn, *cf = *pcf;

```

[↑ Back to docs](cfilters_c_docs.md)

### `cft`

```
  if(cf->next)
    cf->next->cft->do_close(cf->next, data);
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `chain`

```

void Curl_conn_cf_discard_chain(struct Curl_cfilter **pcf,
                                struct Curl_easy *data)
```

[↑ Back to docs](cfilters_c_docs.md)

### `chance`

```
    cf = cf->next;
  /* From there on, give all filters a chance to adjust the pollset.
   * Lower filters are called later, so they may override */
```

[↑ Back to docs](cfilters_c_docs.md)

### `char`

```
void Curl_cf_def_get_host(struct Curl_cfilter *cf, struct Curl_easy *data,
                          const char **phost, const char **pdisplay_host,
 ...
```

[↑ Back to docs](cfilters_c_docs.md)

### `checked`

```
        else
          /* is READ, since we checked MASK_RW above */
          Curl_pollset_add_in(data, ps, socks[i]);
```

[↑ Back to docs](cfilters_c_docs.md)

### `close`

```
/* used by unit2600.c */
void Curl_cf_def_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `cntrl`

```

CURLcode Curl_cf_def_cntrl(struct Curl_cfilter *cf,
                                struct Curl_easy *data,
```

[↑ Back to docs](cfilters_c_docs.md)

### `code`

```

CURLcode Curl_cf_def_shutdown(struct Curl_cfilter *cf,
                              struct Curl_easy *data, bool *done)
```

[↑ Back to docs](cfilters_c_docs.md)

### `complete`

```
 * Notify connection filters that the transfer represented by `data`
 * is finished - eventually premature, e.g. before being complete.
 */
```

[↑ Back to docs](cfilters_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "url.h" /* for Curl_safefree() */
```

[↑ Back to docs](cfilters_c_docs.md)

### `conn_report_connect_stats`

```

static void conn_report_connect_stats(struct Curl_easy *data,
                                      struct connectdata *conn);
```

[↑ Back to docs](cfilters_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "url.h" /* for Curl_safefree() */
```

[↑ Back to docs](cfilters_c_docs.md)

### `connectdata`

```
static void conn_report_connect_stats(struct Curl_easy *data,
                                      struct connectdata *conn);

```

[↑ Back to docs](cfilters_c_docs.md)

### `connected`

```
{
  cf->connected = FALSE;
  if(cf->next)
```

[↑ Back to docs](cfilters_c_docs.md)

### `connection`

```
  if(!Curl_shutdown_started(data, sockindex)) {
    DEBUGF(infof(data, "shutdown start on%s connection",
           sockindex? " secondary" : ""));
```

[↑ Back to docs](cfilters_c_docs.md)

### `const`

```
void Curl_cf_def_get_host(struct Curl_cfilter *cf, struct Curl_easy *data,
                          const char **phost, const char **pdisplay_host,
 ...
```

[↑ Back to docs](cfilters_c_docs.md)

### `continue`

```
    if(Curl_cf_def_cntrl == cf->cft->cntrl)
      continue;
    result = cf->cft->cntrl(cf, data, event, arg1, arg2);
```

[↑ Back to docs](cfilters_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cfilters_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `ctx`

```
                        const struct Curl_cftype *cft,
                        void *ctx)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](cfilters_c_docs.md)

### `curl_socket_t`

```

curl_socket_t Curl_conn_cf_get_socket(struct Curl_cfilter *cf,
                                      struct Curl_easy *data)
```

[↑ Back to docs](cfilters_c_docs.md)

### `curltime`

```
  timediff_t timeout_ms;
  struct curltime now;

```

[↑ Back to docs](cfilters_c_docs.md)

### `current`

```

size_t Curl_conn_get_max_concurrent(struct Curl_easy *data,
                                     struct connectdata *conn,
```

[↑ Back to docs](cfilters_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(data->conn);
  /* it is valid to call that without filters being present */
```

[↑ Back to docs](cfilters_c_docs.md)

### `DEBUGBUILD`

```
  conn = data->conn;
#ifdef DEBUGBUILD
  {
```

[↑ Back to docs](cfilters_c_docs.md)

### `DEBUGF`

```
  if(!Curl_shutdown_started(data, sockindex)) {
    DEBUGF(infof(data, "shutdown start on%s connection",
           sockindex? " secondary" : ""));
```

[↑ Back to docs](cfilters_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `data`

```

#include "urldata.h"
#include "strerror.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](cfilters_c_docs.md)

### `debugging`

```
  else {
    /* Some filter ask during shutdown for this, mainly for debugging
     * purposes. We hand out the defaults, however this is not always
```

[↑ Back to docs](cfilters_c_docs.md)

### `defaults`

```
    /* Some filter ask during shutdown for this, mainly for debugging
     * purposes. We hand out the defaults, however this is not always
     * acc...
```

[↑ Back to docs](cfilters_c_docs.md)

### `define`

```
#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
#endif
```

[↑ Back to docs](cfilters_c_docs.md)

### `defined`

```
  if(add_flags) {
    /* Having more SOCKETS per easy handle than what is defined
     * is a programming error. This indicates that we need
```

[↑ Back to docs](cfilters_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cfilters_c_docs.md)

### `destroy`

```
      cfn = cf->next;
      /* prevent destroying filter to mess with its sub-chain, since
       * we have the reference now and will call destroy on...
```

[↑ Back to docs](cfilters_c_docs.md)

### `destroy_always`

```
                              struct Curl_easy *data,
                              bool destroy_always)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `destroying`

```
      cfn = cf->next;
      /* prevent destroying filter to mess with its sub-chain, since
       * we have the reference now and will call destroy on...
```

[↑ Back to docs](cfilters_c_docs.md)

### `discard`

```

void Curl_conn_cf_discard_chain(struct Curl_cfilter **pcf,
                                struct Curl_easy *data)
```

[↑ Back to docs](cfilters_c_docs.md)

### `dispname`

```
    *phost = cf->conn->host.name;
    *pdisplay_host = cf->conn->host.dispname;
    *pport = cf->conn->primary.remote_port;
```

[↑ Back to docs](cfilters_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cfilters_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cfilters_c_docs.md)

### `do_close`

```
  if(cf->next)
    cf->next->cft->do_close(cf->next, data);
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `do_connect`

```
  if(cf)
    return cf->cft->do_connect(cf, data, blocking, done);
  return CURLE_FAILED_INIT;
```

[↑ Back to docs](cfilters_c_docs.md)

### `do_in`

```
                      struct easy_pollset *ps, curl_socket_t sock,
                      bool do_in, bool do_out)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `do_out`

```
                      struct easy_pollset *ps, curl_socket_t sock,
                      bool do_in, bool do_out)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `do_pause`

```

CURLcode Curl_conn_ev_data_pause(struct Curl_easy *data, bool do_pause)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `do_recv`

```
  return cf->next?
    cf->next->cft->do_recv(cf->next, data, buf, len, err) :
    CURLE_SEND_ERROR;
```

[↑ Back to docs](cfilters_c_docs.md)

### `do_send`

```
  return cf->next?
    cf->next->cft->do_send(cf->next, data, buf, len, err) :
    CURLE_RECV_ERROR;
```

[↑ Back to docs](cfilters_c_docs.md)

### `do_shutdown`

```
      bool cfdone = FALSE;
      result = cf->cft->do_shutdown(cf, data, &cfdone);
      if(result) {
```

[↑ Back to docs](cfilters_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `done`

```
CURLcode Curl_cf_def_shutdown(struct Curl_cfilter *cf,
                              struct Curl_easy *data, bool *done)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `down`

```

CURLcode Curl_cf_def_shutdown(struct Curl_cfilter *cf,
                              struct Curl_easy *data, bool *done)
```

[↑ Back to docs](cfilters_c_docs.md)

### `during`

```
  else {
    /* Some filter ask during shutdown for this, mainly for debugging
     * purposes. We hand out the defaults, however this is not always
```

[↑ Back to docs](cfilters_c_docs.md)

### `dynamic`

```
     * Since we use this in tight loops, we do not want to make
     * the pollset dynamic unnecessarily.
     * The current maximum in practise is HT...
```

[↑ Back to docs](cfilters_c_docs.md)


## E

### `easy`

```
/* used by unit2600.c */
void Curl_cf_def_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `easy_pollset`

```
                                 struct Curl_easy *data,
                                 struct easy_pollset *ps)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `else`

```
    cf->next->cft->get_host(cf->next, data, phost, pdisplay_host, pport);
  else {
    *phost = cf->conn->host.name;
```

[↑ Back to docs](cfilters_c_docs.md)

### `endif`

```
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
#endif

```

[↑ Back to docs](cfilters_c_docs.md)

### `err`

```
#include "urldata.h"
#include "strerror.h"
#include "cfilters.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `error`

```
#include "urldata.h"
#include "strerror.h"
#include "cfilters.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `etc`

```
     * purposes. We hand out the defaults, however this is not always
     * accurate, as the connection might be tunneled, etc. But all that
     * s...
```

[↑ Back to docs](cfilters_c_docs.md)

### `event`

```
      cfn = cf->next;
      /* prevent destroying filter to mess with its sub-chain, since
       * we have the reference now and will call destroy on...
```

[↑ Back to docs](cfilters_c_docs.md)

### `events`

```
  for(i = 0; i < ps.num; ++i) {
    short events = 0;
    if(ps.actions[i] & CURL_POLL_IN) {
```

[↑ Back to docs](cfilters_c_docs.md)

### `eventually`

```
 * Notify connection filters that the transfer represented by `data`
 * is finished - eventually premature, e.g. before being complete.
 */
```

[↑ Back to docs](cfilters_c_docs.md)

### `everything`

```
 * Notify connection filters that the transfer represented by `data`
 * is done with sending data (e.g. has uploaded everything).
 */
```

[↑ Back to docs](cfilters_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `eyeballing`

```
     * the pollset dynamic unnecessarily.
     * The current maximum in practise is HTTP/3 eyeballing where
     * we have up to 4 sockets involved in...
```

[↑ Back to docs](cfilters_c_docs.md)


## F

### `FALSE`

```
{
  cf->connected = FALSE;
  if(cf->next)
```

[↑ Back to docs](cfilters_c_docs.md)

### `FIRSTSOCKET`

```
{
  struct Curl_cfilter *cf = conn->cfilter[FIRSTSOCKET];
  if(cf) {
```

[↑ Back to docs](cfilters_c_docs.md)

### `From`

```
    cf = cf->next;
  /* From there on, give all filters a chance to adjust the pollset.
   * Lower filters are called later, so they may override */
```

[↑ Back to docs](cfilters_c_docs.md)

### `failed`

```
      if(result) {
        CURL_TRC_CF(data, cf, "shut down failed with %d", result);
        return result;
```

[↑ Back to docs](cfilters_c_docs.md)

### `failf`

```
    if(timeout_ms < 0) {
      failf(data, "SSL shutdown timeout");
      return CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](cfilters_c_docs.md)

### `fake_sclose`

```
                               CF_CTRL_FORGET_SOCKET, 0, NULL);
    fake_sclose(data->conn->sock[sockindex]);
    data->conn->sock[sockindex] = CURL_S...
```

[↑ Back to docs](cfilters_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cfilters_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `filter`

```
#include "strerror.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `filters`

```
#include "strerror.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `finished`

```
 * Notify connection filters that the transfer represented by `data`
 * is finished - eventually premature, e.g. before being complete.
 */
```

[↑ Back to docs](cfilters_c_docs.md)

### `first`

```
  DEBUGASSERT(data->conn);
  /* Get the first connected filter that is not shut down already. */
  cf = data->conn->cfilter[sockindex];
```

[↑ Back to docs](cfilters_c_docs.md)

### `flags`

```
      return TRUE;
    if(cf->cft->flags & CF_TYPE_IP_CONNECT)
      return FALSE;
```

[↑ Back to docs](cfilters_c_docs.md)

### `for`

```
#include "connect.h"
#include "url.h" /* for Curl_safefree() */
#include "sendf.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `force`

```
  {
    /* Allow debug builds to override this logic to force short sends
    */
```

[↑ Back to docs](cfilters_c_docs.md)

### `found`

```
  struct Curl_cfilter **pprev = &cf->next;
  bool found = FALSE;

```

[↑ Back to docs](cfilters_c_docs.md)

### `free`

```
#include "connect.h"
#include "url.h" /* for Curl_safefree() */
#include "sendf.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `from`

```

  /* remove from sub-chain and destroy */
  DEBUGASSERT(cf);
```

[↑ Back to docs](cfilters_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cfilters_c_docs.md)


## G

### `GETSOCK_MASK_RW`

```
    for(i = 0; i < MAX_SOCKSPEREASYHANDLE; ++i) {
      if(!(bitmap & GETSOCK_MASK_RW(i)) || !VALID_SOCK((socks[i]))) {
        break;
```

[↑ Back to docs](cfilters_c_docs.md)

### `GETSOCK_READSOCK`

```
      }
      if(bitmap & GETSOCK_READSOCK(i)) {
        if(bitmap & GETSOCK_WRITESOCK(i))
```

[↑ Back to docs](cfilters_c_docs.md)

### `GETSOCK_WRITESOCK`

```
      if(bitmap & GETSOCK_READSOCK(i)) {
        if(bitmap & GETSOCK_WRITESOCK(i))
          Curl_pollset_add_inout(data, ps, socks[i]);
```

[↑ Back to docs](cfilters_c_docs.md)

### `Get`

```
  DEBUGASSERT(data->conn);
  /* Get the first connected filter that is not shut down already. */
  cf = data->conn->cfilter[sockindex];
```

[↑ Back to docs](cfilters_c_docs.md)

### `get_host`

```

void Curl_cf_def_get_host(struct Curl_cfilter *cf, struct Curl_easy *data,
                          const char **phost, const char **pdisplay_host,
```

[↑ Back to docs](cfilters_c_docs.md)

### `get_socks_cb`

```
                            struct easy_pollset *ps,
                            int (*get_socks_cb)(struct Curl_easy *data,
                         ...
```

[↑ Back to docs](cfilters_c_docs.md)

### `getenv`

```
    */
    char *p = getenv("CURL_SMALLSENDS");
    if(p) {
```

[↑ Back to docs](cfilters_c_docs.md)

### `give`

```
    cf = cf->next;
  /* From there on, give all filters a chance to adjust the pollset.
   * Lower filters are called later, so they may override */
```

[↑ Back to docs](cfilters_c_docs.md)

### `gone`

```
     * accurate, as the connection might be tunneled, etc. But all that
     * state is already gone here. */
    *phost = data->conn->host.name;
```

[↑ Back to docs](cfilters_c_docs.md)

### `goto`

```
  if(!cf)
    goto out;

```

[↑ Back to docs](cfilters_c_docs.md)


## H

### `HTTP`

```
     * the pollset dynamic unnecessarily.
     * The current maximum in practise is HTTP/3 eyeballing where
     * we have up to 4 sockets involved in...
```

[↑ Back to docs](cfilters_c_docs.md)

### `Having`

```
  if(add_flags) {
    /* Having more SOCKETS per easy handle than what is defined
     * is a programming error. This indicates that we need
```

[↑ Back to docs](cfilters_c_docs.md)

### `hand`

```
    /* Some filter ask during shutdown for this, mainly for debugging
     * purposes. We hand out the defaults, however this is not always
     * acc...
```

[↑ Back to docs](cfilters_c_docs.md)

### `handle`

```
  if(add_flags) {
    /* Having more SOCKETS per easy handle than what is defined
     * is a programming error. This indicates that we need
```

[↑ Back to docs](cfilters_c_docs.md)

### `has`

```
  return cf->next?
    cf->next->cft->has_data_pending(cf->next, data) : FALSE;
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `has_data_pending`

```
  return cf->next?
    cf->next->cft->has_data_pending(cf->next, data) : FALSE;
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cfilters_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `here`

```
{
  /* Get the lowest not-connected filter, if there are any */
  while(cf && !cf->connected && cf->next && !cf->next->connected)
```

[↑ Back to docs](cfilters_c_docs.md)

### `host`

```

void Curl_cf_def_get_host(struct Curl_cfilter *cf, struct Curl_easy *data,
                          const char **phost, const char **pdisplay_host,
```

[↑ Back to docs](cfilters_c_docs.md)

### `however`

```
    /* Some filter ask during shutdown for this, mainly for debugging
     * purposes. We hand out the defaults, however this is not always
     * acc...
```

[↑ Back to docs](cfilters_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `ifdef`

```

#ifdef UNITTESTS
/* used by unit2600.c */
```

[↑ Back to docs](cfilters_c_docs.md)

### `ifndef`

```

#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
```

[↑ Back to docs](cfilters_c_docs.md)

### `ignore_result`

```
                            struct Curl_easy *data,
                            bool ignore_result,
                            int event, int arg1, v...
```

[↑ Back to docs](cfilters_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](cfilters_c_docs.md)

### `index`

```
void Curl_conn_cf_discard_all(struct Curl_easy *data,
                              struct connectdata *conn, int index)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `indicates`

```
    /* Having more SOCKETS per easy handle than what is defined
     * is a programming error. This indicates that we need
     * to raise this limit,...
```

[↑ Back to docs](cfilters_c_docs.md)

### `infof`

```
  if(!Curl_shutdown_started(data, sockindex)) {
    DEBUGF(infof(data, "shutdown start on%s connection",
           sockindex? " secondary" : ""));
```

[↑ Back to docs](cfilters_c_docs.md)

### `input_pending`

```
                               struct Curl_easy *data,
                               bool *input_pending)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `involved`

```
     * The current maximum in practise is HTTP/3 eyeballing where
     * we have up to 4 sockets involved in connection setup.
     */
```

[↑ Back to docs](cfilters_c_docs.md)

### `is_alive`

```

bool Curl_cf_def_conn_is_alive(struct Curl_cfilter *cf,
                               struct Curl_easy *data,
```

[↑ Back to docs](cfilters_c_docs.md)

### `its`

```
      cfn = cf->next;
      /* prevent destroying filter to mess with its sub-chain, since
       * we have the reference now and will call destroy on...
```

[↑ Back to docs](cfilters_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `keep_alive`

```

CURLcode Curl_cf_def_conn_keep_alive(struct Curl_cfilter *cf,
                                     struct Curl_easy *data)
```

[↑ Back to docs](cfilters_c_docs.md)

### `keepalive`

```
      conn_report_connect_stats(data, data->conn);
      data->conn->keepalive = Curl_now();
    }
```

[↑ Back to docs](cfilters_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `Lower`

```
  /* From there on, give all filters a chance to adjust the pollset.
   * Lower filters are called later, so they may override */
  while(cf) {
```

[↑ Back to docs](cfilters_c_docs.md)

### `larger`

```
     * is a programming error. This indicates that we need
     * to raise this limit, making easy_pollset larger.
     * Since we use this in tight l...
```

[↑ Back to docs](cfilters_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `later`

```
  /* From there on, give all filters a chance to adjust the pollset.
   * Lower filters are called later, so they may override */
  while(cf) {
```

[↑ Back to docs](cfilters_c_docs.md)

### `len`

```
ssize_t  Curl_cf_def_send(struct Curl_cfilter *cf, struct Curl_easy *data,
                          const void *buf, size_t len, CURLcode *err)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cfilters_c_docs.md)

### `limit`

```
     * is a programming error. This indicates that we need
     * to raise this limit, making easy_pollset larger.
     * Since we use this in tight l...
```

[↑ Back to docs](cfilters_c_docs.md)

### `logic`

```
  {
    /* Allow debug builds to override this logic to force short sends
    */
```

[↑ Back to docs](cfilters_c_docs.md)

### `loops`

```
     * to raise this limit, making easy_pollset larger.
     * Since we use this in tight loops, we do not want to make
     * the pollset dynamic unn...
```

[↑ Back to docs](cfilters_c_docs.md)

### `lowest`

```
{
  /* Get the lowest not-connected filter, if there are any */
  while(cf && !cf->connected && cf->next && !cf->next->connected)
```

[↑ Back to docs](cfilters_c_docs.md)


## M

### `MASK_RW`

```
    for(i = 0; i < MAX_SOCKSPEREASYHANDLE; ++i) {
      if(!(bitmap & GETSOCK_MASK_RW(i)) || !VALID_SOCK((socks[i]))) {
        break;
```

[↑ Back to docs](cfilters_c_docs.md)

### `MAX_SOCKSPEREASYHANDLE`

```
  struct easy_pollset ps;
  struct pollfd pfds[MAX_SOCKSPEREASYHANDLE];
  unsigned int i, npfds = 0;
```

[↑ Back to docs](cfilters_c_docs.md)

### `mainly`

```
  else {
    /* Some filter ask during shutdown for this, mainly for debugging
     * purposes. We hand out the defaults, however this is not always
```

[↑ Back to docs](cfilters_c_docs.md)

### `make`

```
     * to raise this limit, making easy_pollset larger.
     * Since we use this in tight loops, we do not want to make
     * the pollset dynamic unn...
```

[↑ Back to docs](cfilters_c_docs.md)

### `making`

```
     * is a programming error. This indicates that we need
     * to raise this limit, making easy_pollset larger.
     * Since we use this in tight l...
```

[↑ Back to docs](cfilters_c_docs.md)

### `maximum`

```
     * the pollset dynamic unnecessarily.
     * The current maximum in practise is HTTP/3 eyeballing where
     * we have up to 4 sockets involved in...
```

[↑ Back to docs](cfilters_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_c_docs.md)

### `mem`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](cfilters_c_docs.md)

### `memmove`

```
        if((i + 1) < ps->num) {
          memmove(&ps->sockets[i], &ps->sockets[i + 1],
                  (ps->num - (i + 1)) * sizeof(ps->sockets[0])...
```

[↑ Back to docs](cfilters_c_docs.md)

### `memset`

```
  DEBUGASSERT(data->conn);
  memset(&ps, 0, sizeof(ps));
  memset(pfds, 0, sizeof(pfds));
```

[↑ Back to docs](cfilters_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_c_docs.md)

### `mess`

```
      cfn = cf->next;
      /* prevent destroying filter to mess with its sub-chain, since
       * we have the reference now and will call destroy on...
```

[↑ Back to docs](cfilters_c_docs.md)

### `might`

```
     * purposes. We hand out the defaults, however this is not always
     * accurate, as the connection might be tunneled, etc. But all that
     * s...
```

[↑ Back to docs](cfilters_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_c_docs.md)

### `more`

```
  if(add_flags) {
    /* Having more SOCKETS per easy handle than what is defined
     * is a programming error. This indicates that we need
```

[↑ Back to docs](cfilters_c_docs.md)

### `multiif`

```
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
#include "multiif.h"
#include "progress.h"
```

[↑ Back to docs](cfilters_c_docs.md)


## N

### `NOP`

```
{
  /* NOP */
  (void)cf;
```

[↑ Back to docs](cfilters_c_docs.md)

### `NULL`

```
  if(cf) {
    *pcf = NULL;
    while(cf) {
```

[↑ Back to docs](cfilters_c_docs.md)

### `Notify`

```
/**
 * Notify connection filters that the transfer represented by `data`
 * is done with sending data (e.g. has uploaded everything).
```

[↑ Back to docs](cfilters_c_docs.md)

### `name`

```
  else {
    *phost = cf->conn->host.name;
    *pdisplay_host = cf->conn->host.dispname;
```

[↑ Back to docs](cfilters_c_docs.md)

### `need`

```
    /* Having more SOCKETS per easy handle than what is defined
     * is a programming error. This indicates that we need
     * to raise this limit,...
```

[↑ Back to docs](cfilters_c_docs.md)

### `next`

```
  cf->connected = FALSE;
  if(cf->next)
    cf->next->cft->do_close(cf->next, data);
```

[↑ Back to docs](cfilters_c_docs.md)

### `not`

```
  DEBUGASSERT(data->conn);
  /* Get the first connected filter that is not shut down already. */
  cf = data->conn->cfilter[sockindex];
```

[↑ Back to docs](cfilters_c_docs.md)

### `now`

```
      /* prevent destroying filter to mess with its sub-chain, since
       * we have the reference now and will call destroy on it.
       */
```

[↑ Back to docs](cfilters_c_docs.md)

### `npfds`

```
  struct pollfd pfds[MAX_SOCKSPEREASYHANDLE];
  unsigned int i, npfds = 0;

```

[↑ Back to docs](cfilters_c_docs.md)

### `nread`

```
  if(cf) {
    ssize_t nread = cf->cft->do_recv(cf, data, buf, len, code);
    DEBUGASSERT(nread >= 0 || *code);
```

[↑ Back to docs](cfilters_c_docs.md)

### `num`

```

ssize_t Curl_cf_recv(struct Curl_easy *data, int num, char *buf,
                     size_t len, CURLcode *code)
```

[↑ Back to docs](cfilters_c_docs.md)

### `nwritten`

```
  if(cf) {
    ssize_t nwritten = cf->cft->do_send(cf, data, mem, len, code);
    DEBUGASSERT(nwritten >= 0 || *code);
```

[↑ Back to docs](cfilters_c_docs.md)


## O

### `Otherwise`

```
  /* if the top filter has not connected, ask it (and its sub-filters)
   * for the socket. Otherwise conn->sock[sockindex] should have it.
   */
```

[↑ Back to docs](cfilters_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `out`

```
  DEBUGASSERT(data->conn);
  /* it is valid to call that without filters being present */
  cf = data->conn->cfilter[index];
```

[↑ Back to docs](cfilters_c_docs.md)

### `overlap`

```
  DEBUGASSERT(remove_flags <= (CURL_POLL_IN|CURL_POLL_OUT));
  DEBUGASSERT((add_flags&remove_flags) == 0); /* no overlap */
  for(i = 0; i < ps->num; ...
```

[↑ Back to docs](cfilters_c_docs.md)

### `override`

```
  /* From there on, give all filters a chance to adjust the pollset.
   * Lower filters are called later, so they may override */
  while(cf) {
```

[↑ Back to docs](cfilters_c_docs.md)


## P

### `POLLIN`

```
    if(ps.actions[i] & CURL_POLL_IN) {
      events |= POLLIN;
    }
```

[↑ Back to docs](cfilters_c_docs.md)

### `POLLOUT`

```
    if(ps.actions[i] & CURL_POLL_OUT) {
      events |= POLLOUT;
    }
```

[↑ Back to docs](cfilters_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](cfilters_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cfilters_c_docs.md)

### `pcf`

```

void Curl_conn_cf_discard_chain(struct Curl_cfilter **pcf,
                                struct Curl_easy *data)
```

[↑ Back to docs](cfilters_c_docs.md)

### `pdisplay_host`

```
void Curl_cf_def_get_host(struct Curl_cfilter *cf, struct Curl_easy *data,
                          const char **phost, const char **pdisplay_host,
 ...
```

[↑ Back to docs](cfilters_c_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cfilters_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cfilters_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cfilters_c_docs.md)

### `pessimistic`

```
    cf->next->cft->is_alive(cf->next, data, input_pending) :
    FALSE; /* pessimistic in absence of data */
}
```

[↑ Back to docs](cfilters_c_docs.md)

### `pfds`

```
  struct easy_pollset ps;
  struct pollfd pfds[MAX_SOCKSPEREASYHANDLE];
  unsigned int i, npfds = 0;
```

[↑ Back to docs](cfilters_c_docs.md)

### `phost`

```
void Curl_cf_def_get_host(struct Curl_cfilter *cf, struct Curl_easy *data,
                          const char **phost, const char **pdisplay_host,
 ...
```

[↑ Back to docs](cfilters_c_docs.md)

### `pnext`

```
{
  struct Curl_cfilter *tail, **pnext;

```

[↑ Back to docs](cfilters_c_docs.md)

### `pnwritten`

```
                        const void *buf, size_t blen,
                        size_t *pnwritten)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `poll`

```

void Curl_cf_def_adjust_pollset(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](cfilters_c_docs.md)

### `pollfd`

```
  struct easy_pollset ps;
  struct pollfd pfds[MAX_SOCKSPEREASYHANDLE];
  unsigned int i, npfds = 0;
```

[↑ Back to docs](cfilters_c_docs.md)

### `pollset`

```

void Curl_cf_def_adjust_pollset(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](cfilters_c_docs.md)

### `pport`

```
                          const char **phost, const char **pdisplay_host,
                          int *pport)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `pprev`

```
{
  struct Curl_cfilter **pprev = &cf->next;
  bool found = FALSE;
```

[↑ Back to docs](cfilters_c_docs.md)

### `practise`

```
     * the pollset dynamic unnecessarily.
     * The current maximum in practise is HTTP/3 eyeballing where
     * we have up to 4 sockets involved in...
```

[↑ Back to docs](cfilters_c_docs.md)

### `premature`

```
 * Notify connection filters that the transfer represented by `data`
 * is finished - eventually premature, e.g. before being complete.
 */
```

[↑ Back to docs](cfilters_c_docs.md)

### `pres1`

```
                           struct Curl_easy *data,
                           int query, int *pres1, void *pres2)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `pres2`

```
                           struct Curl_easy *data,
                           int query, int *pres1, void *pres2)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `present`

```
  DEBUGASSERT(data->conn);
  /* it is valid to call that without filters being present */
  cf = data->conn->cfilter[index];
```

[↑ Back to docs](cfilters_c_docs.md)

### `prevent`

```
      cfn = cf->next;
      /* prevent destroying filter to mess with its sub-chain, since
       * we have the reference now and will call destroy on...
```

[↑ Back to docs](cfilters_c_docs.md)

### `primary`

```
    *pdisplay_host = cf->conn->host.dispname;
    *pport = cf->conn->primary.remote_port;
  }
```

[↑ Back to docs](cfilters_c_docs.md)

### `programming`

```
    /* Having more SOCKETS per easy handle than what is defined
     * is a programming error. This indicates that we need
     * to raise this limit,...
```

[↑ Back to docs](cfilters_c_docs.md)

### `progress`

```
#include "multiif.h"
#include "progress.h"
#include "select.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `ps_add`

```

static void ps_add(struct Curl_easy *data, struct easy_pollset *ps,
                   int bitmap, curl_socket_t *socks)
```

[↑ Back to docs](cfilters_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_c_docs.md)

### `purposes`

```
    /* Some filter ask during shutdown for this, mainly for debugging
     * purposes. We hand out the defaults, however this is not always
     * acc...
```

[↑ Back to docs](cfilters_c_docs.md)

### `pwant_read`

```
                        struct easy_pollset *ps, curl_socket_t sock,
                        bool *pwant_read, bool *pwant_write)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `pwant_write`

```
                        struct easy_pollset *ps, curl_socket_t sock,
                        bool *pwant_read, bool *pwant_write)
{
```

[↑ Back to docs](cfilters_c_docs.md)


## Q

### `query`

```

CURLcode Curl_cf_def_query(struct Curl_cfilter *cf,
                           struct Curl_easy *data,
```

[↑ Back to docs](cfilters_c_docs.md)


## R

### `READ`

```
      }
      if(bitmap & GETSOCK_READSOCK(i)) {
        if(bitmap & GETSOCK_WRITESOCK(i))
```

[↑ Back to docs](cfilters_c_docs.md)

### `raise`

```
     * is a programming error. This indicates that we need
     * to raise this limit, making easy_pollset larger.
     * Since we use this in tight l...
```

[↑ Back to docs](cfilters_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cfilters_c_docs.md)

### `recv`

```

ssize_t  Curl_cf_def_recv(struct Curl_cfilter *cf, struct Curl_easy *data,
                          char *buf, size_t len, CURLcode *err)
```

[↑ Back to docs](cfilters_c_docs.md)

### `reference`

```
      /* prevent destroying filter to mess with its sub-chain, since
       * we have the reference now and will call destroy on it.
       */
```

[↑ Back to docs](cfilters_c_docs.md)

### `remote_port`

```
    *pdisplay_host = cf->conn->host.dispname;
    *pport = cf->conn->primary.remote_port;
  }
```

[↑ Back to docs](cfilters_c_docs.md)

### `remove`

```

  /* remove from sub-chain and destroy */
  DEBUGASSERT(cf);
```

[↑ Back to docs](cfilters_c_docs.md)

### `remove_flags`

```
                       struct easy_pollset *ps, curl_socket_t sock,
                       int add_flags, int remove_flags)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `represented`

```
/**
 * Notify connection filters that the transfer represented by `data`
 * is done with sending data (e.g. has uploaded everything).
```

[↑ Back to docs](cfilters_c_docs.md)

### `required`

```
#include "sendf.h"
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
#include "multiif.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `result`

```
  struct Curl_cfilter *cf;
  CURLcode result = CURLE_OK;
  timediff_t timeout_ms;
```

[↑ Back to docs](cfilters_c_docs.md)

### `return`

```
  *done = TRUE;
  return CURLE_OK;
}
```

[↑ Back to docs](cfilters_c_docs.md)


## S

### `SECONDARYSOCKET`

```
  if(data && data->conn &&
     sockfd != CURL_SOCKET_BAD && sockfd == data->conn->sock[SECONDARYSOCKET])
    return SECONDARYSOCKET;
```

[↑ Back to docs](cfilters_c_docs.md)

### `SOCKETS`

```
  if(add_flags) {
    /* Having more SOCKETS per easy handle than what is defined
     * is a programming error. This indicates that we need
```

[↑ Back to docs](cfilters_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `SSL`

```
    if(timeout_ms < 0) {
      failf(data, "SSL shutdown timeout");
      return CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](cfilters_c_docs.md)

### `Since`

```
     * to raise this limit, making easy_pollset larger.
     * Since we use this in tight loops, we do not want to make
     * the pollset dynamic unn...
```

[↑ Back to docs](cfilters_c_docs.md)

### `Skip`

```
    cf = cf->next;
  /* Skip all filters that have already shut down */
  while(cf && cf->shutdown)
```

[↑ Back to docs](cfilters_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cfilters_c_docs.md)

### `Some`

```
  else {
    /* Some filter ask during shutdown for this, mainly for debugging
     * purposes. We hand out the defaults, however this is not always
```

[↑ Back to docs](cfilters_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `secondary`

```
    DEBUGF(infof(data, "shutdown start on%s connection",
           sockindex? " secondary" : ""));
    Curl_shutdown_start(data, sockindex, &now);
```

[↑ Back to docs](cfilters_c_docs.md)

### `select`

```
#include "progress.h"
#include "select.h"
#include "warnless.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_c_docs.md)

### `send`

```
#include "url.h" /* for Curl_safefree() */
#include "sendf.h"
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
```

[↑ Back to docs](cfilters_c_docs.md)

### `sendf`

```
#include "url.h" /* for Curl_safefree() */
#include "sendf.h"
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
```

[↑ Back to docs](cfilters_c_docs.md)

### `sending`

```
 * Notify connection filters that the transfer represented by `data`
 * is done with sending data (e.g. has uploaded everything).
 */
```

[↑ Back to docs](cfilters_c_docs.md)

### `sends`

```
  {
    /* Allow debug builds to override this logic to force short sends
    */
```

[↑ Back to docs](cfilters_c_docs.md)

### `setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](cfilters_c_docs.md)

### `short`

```
  for(i = 0; i < ps.num; ++i) {
    short events = 0;
    if(ps.actions[i] & CURL_POLL_IN) {
```

[↑ Back to docs](cfilters_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cfilters_c_docs.md)

### `shut`

```

CURLcode Curl_cf_def_shutdown(struct Curl_cfilter *cf,
                              struct Curl_easy *data, bool *done)
```

[↑ Back to docs](cfilters_c_docs.md)

### `shutdown`

```

CURLcode Curl_cf_def_shutdown(struct Curl_cfilter *cf,
                              struct Curl_easy *data, bool *done)
```

[↑ Back to docs](cfilters_c_docs.md)

### `since`

```
      cfn = cf->next;
      /* prevent destroying filter to mess with its sub-chain, since
       * we have the reference now and will call destroy on...
```

[↑ Back to docs](cfilters_c_docs.md)

### `size_t`

```

ssize_t  Curl_cf_def_send(struct Curl_cfilter *cf, struct Curl_easy *data,
                          const void *buf, size_t len, CURLcode *err)
```

[↑ Back to docs](cfilters_c_docs.md)

### `sizeof`

```
#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
#endif
```

[↑ Back to docs](cfilters_c_docs.md)

### `sock`

```
#include "sendf.h"
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
#include "multiif.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `sockaddr`

```
#include "sendf.h"
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
#include "multiif.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `socket`

```
    if(events) {
      pfds[npfds].fd = ps.sockets[i];
      pfds[npfds].events = events;
```

[↑ Back to docs](cfilters_c_docs.md)

### `sockets`

```
    if(events) {
      pfds[npfds].fd = ps.sockets[i];
      pfds[npfds].events = events;
```

[↑ Back to docs](cfilters_c_docs.md)

### `sockfd`

```

int Curl_conn_sockindex(struct Curl_easy *data, curl_socket_t sockfd)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `sockindex`

```

CURLcode Curl_conn_shutdown(struct Curl_easy *data, int sockindex, bool *done)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `socks`

```
static void ps_add(struct Curl_easy *data, struct easy_pollset *ps,
                   int bitmap, curl_socket_t *socks)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cfilters_c_docs.md)

### `ssize_t`

```

ssize_t  Curl_cf_def_send(struct Curl_cfilter *cf, struct Curl_easy *data,
                          const void *buf, size_t len, CURLcode *err)
```

[↑ Back to docs](cfilters_c_docs.md)

### `start`

```
  now = Curl_now();
  if(!Curl_shutdown_started(data, sockindex)) {
    DEBUGF(infof(data, "shutdown start on%s connection",
```

[↑ Back to docs](cfilters_c_docs.md)

### `state`

```
     * accurate, as the connection might be tunneled, etc. But all that
     * state is already gone here. */
    *phost = data->conn->host.name;
```

[↑ Back to docs](cfilters_c_docs.md)

### `static`

```

static void conn_report_connect_stats(struct Curl_easy *data,
                                      struct connectdata *conn);
```

[↑ Back to docs](cfilters_c_docs.md)

### `statistics`

```
/**
 * Update connection statistics
 */
```

[↑ Back to docs](cfilters_c_docs.md)

### `strerror`

```
#include "urldata.h"
#include "strerror.h"
#include "cfilters.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `strtoul`

```
    if(p) {
      size_t altsize = (size_t)strtoul(p, NULL, 10);
      if(altsize)
```

[↑ Back to docs](cfilters_c_docs.md)

### `struct`

```
/* used by unit2600.c */
void Curl_cf_def_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cfilters_c_docs.md)

### `sub`

```
      cfn = cf->next;
      /* prevent destroying filter to mess with its sub-chain, since
       * we have the reference now and will call destroy on...
```

[↑ Back to docs](cfilters_c_docs.md)

### `successfully`

```
      }
      CURL_TRC_CF(data, cf, "shut down successfully");
      cf->shutdown = TRUE;
```

[↑ Back to docs](cfilters_c_docs.md)


## T

### `TIMER_APPCONNECT`

```
    memset(&appconnected, 0, sizeof(appconnected));
    cf->cft->query(cf, data, CF_QUERY_TIMER_APPCONNECT, NULL, &appconnected);
    if(appconnected....
```

[↑ Back to docs](cfilters_c_docs.md)

### `TIMER_CONNECT`

```
    memset(&connected, 0, sizeof(connected));
    cf->cft->query(cf, data, CF_QUERY_TIMER_CONNECT, NULL, &connected);
    if(connected.tv_sec || conne...
```

[↑ Back to docs](cfilters_c_docs.md)

### `TRUE`

```
  (void)data;
  *done = TRUE;
  return CURLE_OK;
```

[↑ Back to docs](cfilters_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cfilters_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cfilters_c_docs.md)

### `tail`

```
{
  struct Curl_cfilter *tail, **pnext;

```

[↑ Back to docs](cfilters_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cfilters_c_docs.md)

### `than`

```
  if(add_flags) {
    /* Having more SOCKETS per easy handle than what is defined
     * is a programming error. This indicates that we need
```

[↑ Back to docs](cfilters_c_docs.md)

### `that`

```
  DEBUGASSERT(data->conn);
  /* it is valid to call that without filters being present */
  cf = data->conn->cfilter[index];
```

[↑ Back to docs](cfilters_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cfilters_c_docs.md)

### `there`

```
{
  /* Get the lowest not-connected filter, if there are any */
  while(cf && !cf->connected && cf->next && !cf->next->connected)
```

[↑ Back to docs](cfilters_c_docs.md)

### `they`

```
  /* From there on, give all filters a chance to adjust the pollset.
   * Lower filters are called later, so they may override */
  while(cf) {
```

[↑ Back to docs](cfilters_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cfilters_c_docs.md)

### `tight`

```
     * to raise this limit, making easy_pollset larger.
     * Since we use this in tight loops, we do not want to make
     * the pollset dynamic unn...
```

[↑ Back to docs](cfilters_c_docs.md)

### `timediff_t`

```
  CURLcode result = CURLE_OK;
  timediff_t timeout_ms;
  struct curltime now;
```

[↑ Back to docs](cfilters_c_docs.md)

### `timeout`

```
  CURLcode result = CURLE_OK;
  timediff_t timeout_ms;
  struct curltime now;
```

[↑ Back to docs](cfilters_c_docs.md)

### `timeout_ms`

```
  CURLcode result = CURLE_OK;
  timediff_t timeout_ms;
  struct curltime now;
```

[↑ Back to docs](cfilters_c_docs.md)

### `top`

```
  cf = data->conn? data->conn->cfilter[sockindex] : NULL;
  /* if the top filter has not connected, ask it (and its sub-filters)
   * for the socket. ...
```

[↑ Back to docs](cfilters_c_docs.md)

### `transfer`

```
/**
 * Notify connection filters that the transfer represented by `data`
 * is done with sending data (e.g. has uploaded everything).
```

[↑ Back to docs](cfilters_c_docs.md)

### `tunneled`

```
     * purposes. We hand out the defaults, however this is not always
     * accurate, as the connection might be tunneled, etc. But all that
     * s...
```

[↑ Back to docs](cfilters_c_docs.md)

### `tv_sec`

```
    cf->cft->query(cf, data, CF_QUERY_TIMER_CONNECT, NULL, &connected);
    if(connected.tv_sec || connected.tv_usec)
      Curl_pgrsTimeWas(data, TIM...
```

[↑ Back to docs](cfilters_c_docs.md)

### `tv_usec`

```
    cf->cft->query(cf, data, CF_QUERY_TIMER_CONNECT, NULL, &connected);
    if(connected.tv_sec || connected.tv_usec)
      Curl_pgrsTimeWas(data, TIM...
```

[↑ Back to docs](cfilters_c_docs.md)


## U

### `UNITTESTS`

```

#ifdef UNITTESTS
/* used by unit2600.c */
```

[↑ Back to docs](cfilters_c_docs.md)

### `Update`

```
/**
 * Update connection statistics
 */
```

[↑ Back to docs](cfilters_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `unit2600`

```
#ifdef UNITTESTS
/* used by unit2600.c */
void Curl_cf_def_close(struct Curl_cfilter *cf, struct Curl_easy *data)
```

[↑ Back to docs](cfilters_c_docs.md)

### `unnecessarily`

```
     * Since we use this in tight loops, we do not want to make
     * the pollset dynamic unnecessarily.
     * The current maximum in practise is HT...
```

[↑ Back to docs](cfilters_c_docs.md)

### `unsigned`

```
  struct pollfd pfds[MAX_SOCKSPEREASYHANDLE];
  unsigned int i, npfds = 0;

```

[↑ Back to docs](cfilters_c_docs.md)

### `uploaded`

```
 * Notify connection filters that the transfer represented by `data`
 * is done with sending data (e.g. has uploaded everything).
 */
```

[↑ Back to docs](cfilters_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cfilters_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "strerror.h"
```

[↑ Back to docs](cfilters_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_c_docs.md)

### `used`

```
#ifdef UNITTESTS
/* used by unit2600.c */
void Curl_cf_def_close(struct Curl_cfilter *cf, struct Curl_easy *data)
```

[↑ Back to docs](cfilters_c_docs.md)


## V

### `VALID_SOCK`

```
  (void)data;
  DEBUGASSERT(VALID_SOCK(sock));
  if(!VALID_SOCK(sock))
```

[↑ Back to docs](cfilters_c_docs.md)

### `valid`

```
  DEBUGASSERT(data->conn);
  /* it is valid to call that without filters being present */
  cf = data->conn->cfilter[index];
```

[↑ Back to docs](cfilters_c_docs.md)

### `void`

```
/* used by unit2600.c */
void Curl_cf_def_close(struct Curl_cfilter *cf, struct Curl_easy *data)
{
```

[↑ Back to docs](cfilters_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cfilters_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cfilters_c_docs.md)

### `want`

```
     * to raise this limit, making easy_pollset larger.
     * Since we use this in tight loops, we do not want to make
     * the pollset dynamic unn...
```

[↑ Back to docs](cfilters_c_docs.md)

### `warnless`

```
#include "select.h"
#include "warnless.h"

```

[↑ Back to docs](cfilters_c_docs.md)

### `what`

```
  if(add_flags) {
    /* Having more SOCKETS per easy handle than what is defined
     * is a programming error. This indicates that we need
```

[↑ Back to docs](cfilters_c_docs.md)

### `where`

```
     * the pollset dynamic unnecessarily.
     * The current maximum in practise is HTTP/3 eyeballing where
     * we have up to 4 sockets involved in...
```

[↑ Back to docs](cfilters_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cfilters_c_docs.md)

### `while`

```
    *pcf = NULL;
    while(cf) {
      cfn = cf->next;
```

[↑ Back to docs](cfilters_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cfilters_c_docs.md)

### `will`

```
      /* prevent destroying filter to mess with its sub-chain, since
       * we have the reference now and will call destroy on it.
       */
```

[↑ Back to docs](cfilters_c_docs.md)

### `with`

```
      cfn = cf->next;
      /* prevent destroying filter to mess with its sub-chain, since
       * we have the reference now and will call destroy on...
```

[↑ Back to docs](cfilters_c_docs.md)

### `without`

```
  DEBUGASSERT(data->conn);
  /* it is valid to call that without filters being present */
  cf = data->conn->cfilter[index];
```

[↑ Back to docs](cfilters_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cfilters_c_docs.md)

### `yet`

```
      else if(!cfdone) {
        CURL_TRC_CF(data, cf, "shut down not done yet");
        return CURLE_OK;
```

[↑ Back to docs](cfilters_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cfilters_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
