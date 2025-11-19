# Keywords Index: multiif.h

**Source:** `third_party/curl/lib/multiif.h`
**Total Keywords:** 256

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multiif_h_docs.md)

### `API`

```
 * sockets we were using is about to be closed. This function will then
 * remove it from the sockethash for this handle to make the multi_socket API
...
```

[↑ Back to docs](multiif_h_docs.md)

### `Add`

```
/*
 * Add a handle and move it into PERFORM state at once. For pushed streams.
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `All`

```
/**
 * Release the borrowed buffer. All references into the buffer become
 * invalid after this.
```

[↑ Back to docs](multiif_h_docs.md)

### `about`

```
 * Used by the connect code to tell the multi_socket code that one of the
 * sockets we were using is about to be closed. This function will then
 * r...
```

[↑ Back to docs](multiif_h_docs.md)

### `accepts`

```

/* Internal version of curl_multi_init() accepts size parameters for the
   socket, connection and dns hashes */
```

[↑ Back to docs](multiif_h_docs.md)

### `after`

```
 * Release the borrowed buffer. All references into the buffer become
 * invalid after this.
 * @param buf the buffer pointer borrowed for coding erro...
```

[↑ Back to docs](multiif_h_docs.md)

### `again`

```
 * behave properly, especially for the case when libcurl will create another
 * socket again and it gets the same file descriptor number.
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `allocate`

```
 * @return CURLE_OK when buffer is available and is returned.
 *         CURLE_OUT_OF_MEMORy on failure to allocate the buffer,
 *         CURLE_FAILE...
```

[↑ Back to docs](multiif_h_docs.md)

### `already`

```
 *         CURLE_FAILED_INIT if the easy handle is without multi.
 *         CURLE_AGAIN if the buffer is borrowed already.
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multiif_h_docs.md)

### `another`

```
 * remove it from the sockethash for this handle to make the multi_socket API
 * behave properly, especially for the case when libcurl will create ano...
```

[↑ Back to docs](multiif_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multiif_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multiif_h_docs.md)


## B

### `BUNDLE_`

```
void Curl_multiuse_state(struct Curl_easy *data,
                         int bundlestate); /* use BUNDLE_* defines */

```

[↑ Back to docs](multiif_h_docs.md)

### `Borrow`

```
/**
 * Borrow the transfer buffer from the multi, suitable
 * for the given transfer `data`. The buffer may only be used in one
```

[↑ Back to docs](multiif_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multiif_h_docs.md)

### `become`

```
/**
 * Release the borrowed buffer. All references into the buffer become
 * invalid after this.
```

[↑ Back to docs](multiif_h_docs.md)

### `before`

```
 * multi processing of the easy handle. It MUST be returned to the
 * multi before it can be borrowed again.
 * Pointers into the buffer remain only v...
```

[↑ Back to docs](multiif_h_docs.md)

### `behave`

```
 * remove it from the sockethash for this handle to make the multi_socket API
 * behave properly, especially for the case when libcurl will create ano...
```

[↑ Back to docs](multiif_h_docs.md)

### `bit`

```

/* the write bits start at bit 16 for the *getsock() bitmap */
#define GETSOCK_WRITEBITSTART 16
```

[↑ Back to docs](multiif_h_docs.md)

### `bitmap`

```

/* the write bits start at bit 16 for the *getsock() bitmap */
#define GETSOCK_WRITEBITSTART 16
```

[↑ Back to docs](multiif_h_docs.md)

### `bits`

```

/* the write bits start at bit 16 for the *getsock() bitmap */
#define GETSOCK_WRITEBITSTART 16
```

[↑ Back to docs](multiif_h_docs.md)

### `bool`

```
void Curl_detach_connection(struct Curl_easy *data);
bool Curl_multiplex_wanted(const struct Curl_multi *multi);
void Curl_set_in_callback(struct Curl...
```

[↑ Back to docs](multiif_h_docs.md)

### `borrowed`

```
 * multi processing of the easy handle. It MUST be returned to the
 * multi before it can be borrowed again.
 * Pointers into the buffer remain only v...
```

[↑ Back to docs](multiif_h_docs.md)

### `buf`

```
/**
 * Borrow the transfer buffer from the multi, suitable
 * for the given transfer `data`. The buffer may only be used in one
```

[↑ Back to docs](multiif_h_docs.md)

### `buffer`

```
/**
 * Borrow the transfer buffer from the multi, suitable
 * for the given transfer `data`. The buffer may only be used in one
```

[↑ Back to docs](multiif_h_docs.md)

### `bundlestate`

```
void Curl_multiuse_state(struct Curl_easy *data,
                         int bundlestate); /* use BUNDLE_* defines */

```

[↑ Back to docs](multiif_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multiif_h_docs.md)

### `CURLE_AGAIN`

```
 *         CURLE_FAILED_INIT if the easy handle is without multi.
 *         CURLE_AGAIN if the buffer is borrowed already.
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `CURLE_FAILED_INIT`

```
 *         CURLE_OUT_OF_MEMORy on failure to allocate the buffer,
 *         CURLE_FAILED_INIT if the easy handle is without multi.
 *         CURLE_A...
```

[↑ Back to docs](multiif_h_docs.md)

### `CURLE_OK`

```
 * @param pbuflen on return, the size of *pbuf or 0 on error
 * @return CURLE_OK when buffer is available and is returned.
 *         CURLE_OUT_OF_MEM...
```

[↑ Back to docs](multiif_h_docs.md)

### `CURLE_OUT_OF_MEMORy`

```
 * @return CURLE_OK when buffer is available and is returned.
 *         CURLE_OUT_OF_MEMORy on failure to allocate the buffer,
 *         CURLE_FAILE...
```

[↑ Back to docs](multiif_h_docs.md)

### `CURLMOPT_MAX_CONCURRENT_STREAMS`

```

/* Return the value of the CURLMOPT_MAX_CONCURRENT_STREAMS option */
unsigned int Curl_multi_max_concurrent_streams(struct Curl_multi *multi);
```

[↑ Back to docs](multiif_h_docs.md)

### `CURLMOPT_MAX_HOST_CONNECTIONS`

```

/* Return the value of the CURLMOPT_MAX_HOST_CONNECTIONS option */
size_t Curl_multi_max_host_connections(struct Curl_multi *multi);
```

[↑ Back to docs](multiif_h_docs.md)

### `CURLMOPT_MAX_TOTAL_CONNECTIONS`

```

/* Return the value of the CURLMOPT_MAX_TOTAL_CONNECTIONS option */
size_t Curl_multi_max_total_connections(struct Curl_multi *multi);
```

[↑ Back to docs](multiif_h_docs.md)

### `CURLMcode`

```
void Curl_expire_done(struct Curl_easy *data, expire_id id);
CURLMcode Curl_update_timer(struct Curl_multi *multi) WARN_UNUSED_RESULT;
void Curl_attac...
```

[↑ Back to docs](multiif_h_docs.md)

### `CURLcode`

```

CURLcode Curl_updatesocket(struct Curl_easy *data);
void Curl_expire(struct Curl_easy *data, timediff_t milli, expire_id);
```

[↑ Back to docs](multiif_h_docs.md)

### `Compare`

```

/* Compare the two pollsets to notify the multi_socket API of changes
 * in socket polling, e.g calling multi->socket_cb() with the changes if
```

[↑ Back to docs](multiif_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_attach_connection`

```
CURLMcode Curl_update_timer(struct Curl_multi *multi) WARN_UNUSED_RESULT;
void Curl_attach_connection(struct Curl_easy *data,
                        ...
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_detach_connection`

```
                             struct connectdata *conn);
void Curl_detach_connection(struct Curl_easy *data);
bool Curl_multiplex_wanted(const struct C...
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_easy`

```

CURLcode Curl_updatesocket(struct Curl_easy *data);
void Curl_expire(struct Curl_easy *data, timediff_t milli, expire_id);
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_expire`

```
CURLcode Curl_updatesocket(struct Curl_easy *data);
void Curl_expire(struct Curl_easy *data, timediff_t milli, expire_id);
void Curl_expire_clear(stru...
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_expire_clear`

```
void Curl_expire(struct Curl_easy *data, timediff_t milli, expire_id);
void Curl_expire_clear(struct Curl_easy *data);
void Curl_expire_done(struct Cu...
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_expire_done`

```
void Curl_expire_clear(struct Curl_easy *data);
void Curl_expire_done(struct Curl_easy *data, expire_id id);
CURLMcode Curl_update_timer(struct Curl_m...
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_is_in_callback`

```
void Curl_set_in_callback(struct Curl_easy *data, bool value);
bool Curl_is_in_callback(struct Curl_easy *data);
CURLcode Curl_preconnect(struct Curl_...
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_multi`

```
void Curl_expire_done(struct Curl_easy *data, expire_id id);
CURLMcode Curl_update_timer(struct Curl_multi *multi) WARN_UNUSED_RESULT;
void Curl_attac...
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_multi_add_perform`

```
 */
CURLMcode Curl_multi_add_perform(struct Curl_multi *multi,
                                 struct Curl_easy *data,
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_multi_closed`

```
/*
 * Curl_multi_closed()
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_multi_connchanged`

```

void Curl_multi_connchanged(struct Curl_multi *multi);

```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_multi_handle`

```
   socket, connection and dns hashes */
struct Curl_multi *Curl_multi_handle(size_t hashsize,
                                     size_t chashsize,
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_multi_max_concurrent_streams`

```
/* Return the value of the CURLMOPT_MAX_CONCURRENT_STREAMS option */
unsigned int Curl_multi_max_concurrent_streams(struct Curl_multi *multi);

```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_multi_max_host_connections`

```
/* Return the value of the CURLMOPT_MAX_HOST_CONNECTIONS option */
size_t Curl_multi_max_host_connections(struct Curl_multi *multi);

```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_multi_max_total_connections`

```
/* Return the value of the CURLMOPT_MAX_TOTAL_CONNECTIONS option */
size_t Curl_multi_max_total_connections(struct Curl_multi *multi);

```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_multi_pollset_ev`

```
 */
CURLMcode Curl_multi_pollset_ev(struct Curl_multi *multi,
                                struct Curl_easy *data,
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_multi_xfer_buf_borrow`

```
 */
CURLcode Curl_multi_xfer_buf_borrow(struct Curl_easy *data,
                                   char **pbuf, size_t *pbuflen);
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_multi_xfer_buf_release`

```
 */
void Curl_multi_xfer_buf_release(struct Curl_easy *data, char *buf);

```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_multi_xfer_ulbuf_borrow`

```
 */
CURLcode Curl_multi_xfer_ulbuf_borrow(struct Curl_easy *data,
                                      char **pbuf, size_t *pbuflen);
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_multi_xfer_ulbuf_release`

```
 */
void Curl_multi_xfer_ulbuf_release(struct Curl_easy *data, char *buf);

```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_multiplex_wanted`

```
void Curl_detach_connection(struct Curl_easy *data);
bool Curl_multiplex_wanted(const struct Curl_multi *multi);
void Curl_set_in_callback(struct Curl...
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_multiuse_state`

```

void Curl_multiuse_state(struct Curl_easy *data,
                         int bundlestate); /* use BUNDLE_* defines */
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_preconnect`

```
bool Curl_is_in_callback(struct Curl_easy *data);
CURLcode Curl_preconnect(struct Curl_easy *data);

```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_set_in_callback`

```
bool Curl_multiplex_wanted(const struct Curl_multi *multi);
void Curl_set_in_callback(struct Curl_easy *data, bool value);
bool Curl_is_in_callback(st...
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_update_timer`

```
void Curl_expire_done(struct Curl_easy *data, expire_id id);
CURLMcode Curl_update_timer(struct Curl_multi *multi) WARN_UNUSED_RESULT;
void Curl_attac...
```

[↑ Back to docs](multiif_h_docs.md)

### `Curl_updatesocket`

```

CURLcode Curl_updatesocket(struct Curl_easy *data);
void Curl_expire(struct Curl_easy *data, timediff_t milli, expire_id);
```

[↑ Back to docs](multiif_h_docs.md)

### `calling`

```
/* Compare the two pollsets to notify the multi_socket API of changes
 * in socket polling, e.g calling multi->socket_cb() with the changes if
 * diff...
```

[↑ Back to docs](multiif_h_docs.md)

### `can`

```
 * multi processing of the easy handle. It MUST be returned to the
 * multi before it can be borrowed again.
 * Pointers into the buffer remain only v...
```

[↑ Back to docs](multiif_h_docs.md)

### `case`

```
 * remove it from the sockethash for this handle to make the multi_socket API
 * behave properly, especially for the case when libcurl will create ano...
```

[↑ Back to docs](multiif_h_docs.md)

### `changes`

```

/* Compare the two pollsets to notify the multi_socket API of changes
 * in socket polling, e.g calling multi->socket_cb() with the changes if
```

[↑ Back to docs](multiif_h_docs.md)

### `char`

```
CURLcode Curl_multi_xfer_buf_borrow(struct Curl_easy *data,
                                   char **pbuf, size_t *pbuflen);
/**
```

[↑ Back to docs](multiif_h_docs.md)

### `chashsize`

```
struct Curl_multi *Curl_multi_handle(size_t hashsize,
                                     size_t chashsize,
                                     size...
```

[↑ Back to docs](multiif_h_docs.md)

### `checking`

```

/* mask for checking if read and/or write is set for index x */
#define GETSOCK_MASK_RW(x) (GETSOCK_READSOCK(x)|GETSOCK_WRITESOCK(x))
```

[↑ Back to docs](multiif_h_docs.md)

### `checks`

```
 * invalid after this.
 * @param buf the buffer pointer borrowed for coding error checks.
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `closed`

```
/*
 * Curl_multi_closed()
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `code`

```

CURLcode Curl_updatesocket(struct Curl_easy *data);
void Curl_expire(struct Curl_easy *data, timediff_t milli, expire_id);
```

[↑ Back to docs](multiif_h_docs.md)

### `coding`

```
 * invalid after this.
 * @param buf the buffer pointer borrowed for coding error checks.
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `conn`

```
CURLMcode Curl_update_timer(struct Curl_multi *multi) WARN_UNUSED_RESULT;
void Curl_attach_connection(struct Curl_easy *data,
                        ...
```

[↑ Back to docs](multiif_h_docs.md)

### `connect`

```
CURLMcode Curl_update_timer(struct Curl_multi *multi) WARN_UNUSED_RESULT;
void Curl_attach_connection(struct Curl_easy *data,
                        ...
```

[↑ Back to docs](multiif_h_docs.md)

### `connectdata`

```
void Curl_attach_connection(struct Curl_easy *data,
                             struct connectdata *conn);
void Curl_detach_connection(struct Curl_ea...
```

[↑ Back to docs](multiif_h_docs.md)

### `connection`

```
CURLMcode Curl_update_timer(struct Curl_multi *multi) WARN_UNUSED_RESULT;
void Curl_attach_connection(struct Curl_easy *data,
                        ...
```

[↑ Back to docs](multiif_h_docs.md)

### `const`

```
void Curl_detach_connection(struct Curl_easy *data);
bool Curl_multiplex_wanted(const struct Curl_multi *multi);
void Curl_set_in_callback(struct Curl...
```

[↑ Back to docs](multiif_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](multiif_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `create`

```
 * remove it from the sockethash for this handle to make the multi_socket API
 * behave properly, especially for the case when libcurl will create ano...
```

[↑ Back to docs](multiif_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `curl_multi_init`

```

/* Internal version of curl_multi_init() accepts size parameters for the
   socket, connection and dns hashes */
```

[↑ Back to docs](multiif_h_docs.md)

### `curl_socket_t`

```

void Curl_multi_closed(struct Curl_easy *data, curl_socket_t s);

```

[↑ Back to docs](multiif_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `data`

```

CURLcode Curl_updatesocket(struct Curl_easy *data);
void Curl_expire(struct Curl_easy *data, timediff_t milli, expire_id);
```

[↑ Back to docs](multiif_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_MULTIIF_H
#define HEADER_CURL_MULTIIF_H
/***************************************************************************
```

[↑ Back to docs](multiif_h_docs.md)

### `defines`

```
void Curl_multiuse_state(struct Curl_easy *data,
                         int bundlestate); /* use BUNDLE_* defines */

```

[↑ Back to docs](multiif_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multiif_h_docs.md)

### `descriptor`

```
 * behave properly, especially for the case when libcurl will create another
 * socket again and it gets the same file descriptor number.
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `differences`

```
 * in socket polling, e.g calling multi->socket_cb() with the changes if
 * differences are seen.
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multiif_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multiif_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multiif_h_docs.md)

### `dns`

```
/* Internal version of curl_multi_init() accepts size parameters for the
   socket, connection and dns hashes */
struct Curl_multi *Curl_multi_handle(...
```

[↑ Back to docs](multiif_h_docs.md)

### `dnssize`

```
                                     size_t chashsize,
                                     size_t dnssize);

```

[↑ Back to docs](multiif_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multiif_h_docs.md)


## E

### `easy`

```

CURLcode Curl_updatesocket(struct Curl_easy *data);
void Curl_expire(struct Curl_easy *data, timediff_t milli, expire_id);
```

[↑ Back to docs](multiif_h_docs.md)

### `easy_pollset`

```
                                struct Curl_easy *data,
                                struct easy_pollset *ps,
                                struc...
```

[↑ Back to docs](multiif_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `endif`

```

#endif /* HEADER_CURL_MULTIIF_H */

```

[↑ Back to docs](multiif_h_docs.md)

### `error`

```
 * @param data    the easy handle
 * @param pbuf    on return, the buffer to use or NULL on error
 * @param pbuflen on return, the size of *pbuf or 0 ...
```

[↑ Back to docs](multiif_h_docs.md)

### `especially`

```
 * remove it from the sockethash for this handle to make the multi_socket API
 * behave properly, especially for the case when libcurl will create ano...
```

[↑ Back to docs](multiif_h_docs.md)

### `expire_id`

```
CURLcode Curl_updatesocket(struct Curl_easy *data);
void Curl_expire(struct Curl_easy *data, timediff_t milli, expire_id);
void Curl_expire_clear(stru...
```

[↑ Back to docs](multiif_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](multiif_h_docs.md)


## F

### `For`

```
/*
 * Add a handle and move it into PERFORM state at once. For pushed streams.
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `failure`

```
 * @return CURLE_OK when buffer is available and is returned.
 *         CURLE_OUT_OF_MEMORy on failure to allocate the buffer,
 *         CURLE_FAILE...
```

[↑ Back to docs](multiif_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multiif_h_docs.md)

### `for`

```
/*
 * Prototypes for library-wide functions provided by multi.c
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `from`

```
 * sockets we were using is about to be closed. This function will then
 * remove it from the sockethash for this handle to make the multi_socket API
...
```

[↑ Back to docs](multiif_h_docs.md)

### `function`

```
/*
 * Prototypes for library-wide functions provided by multi.c
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `functions`

```
/*
 * Prototypes for library-wide functions provided by multi.c
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](multiif_h_docs.md)


## G

### `GETSOCK_BLANK`

```

#define GETSOCK_BLANK 0 /* no bits set */

```

[↑ Back to docs](multiif_h_docs.md)

### `GETSOCK_MASK_RW`

```
/* mask for checking if read and/or write is set for index x */
#define GETSOCK_MASK_RW(x) (GETSOCK_READSOCK(x)|GETSOCK_WRITESOCK(x))

```

[↑ Back to docs](multiif_h_docs.md)

### `GETSOCK_READSOCK`

```
/* set the bit for the given sock number to make the bitmap for readable */
#define GETSOCK_READSOCK(x) (1 << (x))

```

[↑ Back to docs](multiif_h_docs.md)

### `GETSOCK_WRITEBITSTART`

```
/* the write bits start at bit 16 for the *getsock() bitmap */
#define GETSOCK_WRITEBITSTART 16

```

[↑ Back to docs](multiif_h_docs.md)

### `GETSOCK_WRITESOCK`

```
/* set the bit for the given sock number to make the bitmap for writable */
#define GETSOCK_WRITESOCK(x) (1 << (GETSOCK_WRITEBITSTART + (x)))

```

[↑ Back to docs](multiif_h_docs.md)

### `gets`

```

/* the write bits start at bit 16 for the *getsock() bitmap */
#define GETSOCK_WRITEBITSTART 16
```

[↑ Back to docs](multiif_h_docs.md)

### `getsock`

```

/* the write bits start at bit 16 for the *getsock() bitmap */
#define GETSOCK_WRITEBITSTART 16
```

[↑ Back to docs](multiif_h_docs.md)

### `given`

```

/* set the bit for the given sock number to make the bitmap for writable */
#define GETSOCK_WRITESOCK(x) (1 << (GETSOCK_WRITEBITSTART + (x)))
```

[↑ Back to docs](multiif_h_docs.md)


## H

### `HEADER_CURL_MULTIIF_H`

```
#ifndef HEADER_CURL_MULTIIF_H
#define HEADER_CURL_MULTIIF_H
```

[↑ Back to docs](multiif_h_docs.md)

### `handle`

```
   socket, connection and dns hashes */
struct Curl_multi *Curl_multi_handle(size_t hashsize,
                                     size_t chashsize,
```

[↑ Back to docs](multiif_h_docs.md)

### `hashes`

```
/* Internal version of curl_multi_init() accepts size parameters for the
   socket, connection and dns hashes */
struct Curl_multi *Curl_multi_handle(...
```

[↑ Back to docs](multiif_h_docs.md)

### `hashsize`

```
   socket, connection and dns hashes */
struct Curl_multi *Curl_multi_handle(size_t hashsize,
                                     size_t chashsize,
```

[↑ Back to docs](multiif_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multiif_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](multiif_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `Internal`

```

/* Internal version of curl_multi_init() accepts size parameters for the
   socket, connection and dns hashes */
```

[↑ Back to docs](multiif_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_MULTIIF_H
#define HEADER_CURL_MULTIIF_H
```

[↑ Back to docs](multiif_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `index`

```

/* mask for checking if read and/or write is set for index x */
#define GETSOCK_MASK_RW(x) (GETSOCK_READSOCK(x)|GETSOCK_WRITESOCK(x))
```

[↑ Back to docs](multiif_h_docs.md)

### `int`

```
void Curl_multiuse_state(struct Curl_easy *data,
                         int bundlestate); /* use BUNDLE_* defines */

```

[↑ Back to docs](multiif_h_docs.md)

### `into`

```
/*
 * Add a handle and move it into PERFORM state at once. For pushed streams.
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `invalid`

```
 * Release the borrowed buffer. All references into the buffer become
 * invalid after this.
 * @param buf the buffer pointer borrowed for coding erro...
```

[↑ Back to docs](multiif_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](multiif_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `last_ps`

```
                                struct easy_pollset *ps,
                                struct easy_pollset *last_ps);

```

[↑ Back to docs](multiif_h_docs.md)

### `libcurl`

```
 * remove it from the sockethash for this handle to make the multi_socket API
 * behave properly, especially for the case when libcurl will create ano...
```

[↑ Back to docs](multiif_h_docs.md)

### `library`

```
/*
 * Prototypes for library-wide functions provided by multi.c
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multiif_h_docs.md)

### `long`

```
 * multi before it can be borrowed again.
 * Pointers into the buffer remain only valid as long as it is borrowed.
 *
```

[↑ Back to docs](multiif_h_docs.md)


## M

### `MUST`

```
 * for the given transfer `data`. The buffer may only be used in one
 * multi processing of the easy handle. It MUST be returned to the
 * multi befor...
```

[↑ Back to docs](multiif_h_docs.md)

### `make`

```

/* set the bit for the given sock number to make the bitmap for writable */
#define GETSOCK_WRITESOCK(x) (1 << (GETSOCK_WRITEBITSTART + (x)))
```

[↑ Back to docs](multiif_h_docs.md)

### `mask`

```

/* mask for checking if read and/or write is set for index x */
#define GETSOCK_MASK_RW(x) (GETSOCK_READSOCK(x)|GETSOCK_WRITESOCK(x))
```

[↑ Back to docs](multiif_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multiif_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multiif_h_docs.md)

### `milli`

```
CURLcode Curl_updatesocket(struct Curl_easy *data);
void Curl_expire(struct Curl_easy *data, timediff_t milli, expire_id);
void Curl_expire_clear(stru...
```

[↑ Back to docs](multiif_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multiif_h_docs.md)

### `move`

```
 * sockets we were using is about to be closed. This function will then
 * remove it from the sockethash for this handle to make the multi_socket API
...
```

[↑ Back to docs](multiif_h_docs.md)

### `multi`

```
/*
 * Prototypes for library-wide functions provided by multi.c
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `multi_socket`

```
 *
 * Used by the connect code to tell the multi_socket code that one of the
 * sockets we were using is about to be closed. This function will then
```

[↑ Back to docs](multiif_h_docs.md)


## N

### `NULL`

```
 * @param data    the easy handle
 * @param pbuf    on return, the buffer to use or NULL on error
 * @param pbuflen on return, the size of *pbuf or 0 ...
```

[↑ Back to docs](multiif_h_docs.md)

### `notify`

```

/* Compare the two pollsets to notify the multi_socket API of changes
 * in socket polling, e.g calling multi->socket_cb() with the changes if
```

[↑ Back to docs](multiif_h_docs.md)

### `number`

```

/* set the bit for the given sock number to make the bitmap for writable */
#define GETSOCK_WRITESOCK(x) (1 << (GETSOCK_WRITEBITSTART + (x)))
```

[↑ Back to docs](multiif_h_docs.md)


## O

### `once`

```
/*
 * Add a handle and move it into PERFORM state at once. For pushed streams.
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `one`

```
void Curl_expire_clear(struct Curl_easy *data);
void Curl_expire_done(struct Curl_easy *data, expire_id id);
CURLMcode Curl_update_timer(struct Curl_m...
```

[↑ Back to docs](multiif_h_docs.md)

### `only`

```
 * Borrow the transfer buffer from the multi, suitable
 * for the given transfer `data`. The buffer may only be used in one
 * multi processing of the...
```

[↑ Back to docs](multiif_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multiif_h_docs.md)

### `option`

```

/* Return the value of the CURLMOPT_MAX_HOST_CONNECTIONS option */
size_t Curl_multi_max_host_connections(struct Curl_multi *multi);
```

[↑ Back to docs](multiif_h_docs.md)


## P

### `PERFORM`

```
/*
 * Add a handle and move it into PERFORM state at once. For pushed streams.
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `Pointers`

```
 * multi before it can be borrowed again.
 * Pointers into the buffer remain only valid as long as it is borrowed.
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](multiif_h_docs.md)

### `Prototypes`

```
/*
 * Prototypes for library-wide functions provided by multi.c
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `param`

```

/* Internal version of curl_multi_init() accepts size parameters for the
   socket, connection and dns hashes */
```

[↑ Back to docs](multiif_h_docs.md)

### `parameters`

```

/* Internal version of curl_multi_init() accepts size parameters for the
   socket, connection and dns hashes */
```

[↑ Back to docs](multiif_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multiif_h_docs.md)

### `pbuf`

```
 * @param data    the easy handle
 * @param pbuf    on return, the buffer to use or NULL on error
 * @param pbuflen on return, the size of *pbuf or 0 ...
```

[↑ Back to docs](multiif_h_docs.md)

### `pbuflen`

```
 * @param pbuf    on return, the buffer to use or NULL on error
 * @param pbuflen on return, the size of *pbuf or 0 on error
 * @return CURLE_OK when ...
```

[↑ Back to docs](multiif_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](multiif_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](multiif_h_docs.md)

### `pointer`

```
 * invalid after this.
 * @param buf the buffer pointer borrowed for coding error checks.
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `polling`

```
/* Compare the two pollsets to notify the multi_socket API of changes
 * in socket polling, e.g calling multi->socket_cb() with the changes if
 * diff...
```

[↑ Back to docs](multiif_h_docs.md)

### `pollsets`

```

/* Compare the two pollsets to notify the multi_socket API of changes
 * in socket polling, e.g calling multi->socket_cb() with the changes if
```

[↑ Back to docs](multiif_h_docs.md)

### `processing`

```
 * for the given transfer `data`. The buffer may only be used in one
 * multi processing of the easy handle. It MUST be returned to the
 * multi befor...
```

[↑ Back to docs](multiif_h_docs.md)

### `properly`

```
 * remove it from the sockethash for this handle to make the multi_socket API
 * behave properly, especially for the case when libcurl will create ano...
```

[↑ Back to docs](multiif_h_docs.md)

### `provided`

```
/*
 * Prototypes for library-wide functions provided by multi.c
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multiif_h_docs.md)

### `pushed`

```
/*
 * Add a handle and move it into PERFORM state at once. For pushed streams.
 */
```

[↑ Back to docs](multiif_h_docs.md)


## R

### `Release`

```
/**
 * Release the borrowed buffer. All references into the buffer become
 * invalid after this.
```

[↑ Back to docs](multiif_h_docs.md)

### `Return`

```

/* Return the value of the CURLMOPT_MAX_HOST_CONNECTIONS option */
size_t Curl_multi_max_host_connections(struct Curl_multi *multi);
```

[↑ Back to docs](multiif_h_docs.md)

### `read`

```

/* set the bit for the given sock number to make the bitmap for readable */
#define GETSOCK_READSOCK(x) (1 << (x))
```

[↑ Back to docs](multiif_h_docs.md)

### `readable`

```

/* set the bit for the given sock number to make the bitmap for readable */
#define GETSOCK_READSOCK(x) (1 << (x))
```

[↑ Back to docs](multiif_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multiif_h_docs.md)

### `references`

```
/**
 * Release the borrowed buffer. All references into the buffer become
 * invalid after this.
```

[↑ Back to docs](multiif_h_docs.md)

### `remain`

```
 * multi before it can be borrowed again.
 * Pointers into the buffer remain only valid as long as it is borrowed.
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `remove`

```
 * sockets we were using is about to be closed. This function will then
 * remove it from the sockethash for this handle to make the multi_socket API
...
```

[↑ Back to docs](multiif_h_docs.md)

### `return`

```
 * for the given transfer `data`. The buffer may only be used in one
 * multi processing of the easy handle. It MUST be returned to the
 * multi befor...
```

[↑ Back to docs](multiif_h_docs.md)

### `returned`

```
 * for the given transfer `data`. The buffer may only be used in one
 * multi processing of the easy handle. It MUST be returned to the
 * multi befor...
```

[↑ Back to docs](multiif_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](multiif_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `same`

```
 * behave properly, especially for the case when libcurl will create another
 * socket again and it gets the same file descriptor number.
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `seen`

```
 * in socket polling, e.g calling multi->socket_cb() with the changes if
 * differences are seen.
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multiif_h_docs.md)

### `set`

```
bool Curl_multiplex_wanted(const struct Curl_multi *multi);
void Curl_set_in_callback(struct Curl_easy *data, bool value);
bool Curl_is_in_callback(st...
```

[↑ Back to docs](multiif_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multiif_h_docs.md)

### `size`

```

/* Internal version of curl_multi_init() accepts size parameters for the
   socket, connection and dns hashes */
```

[↑ Back to docs](multiif_h_docs.md)

### `size_t`

```
   socket, connection and dns hashes */
struct Curl_multi *Curl_multi_handle(size_t hashsize,
                                     size_t chashsize,
```

[↑ Back to docs](multiif_h_docs.md)

### `sock`

```

CURLcode Curl_updatesocket(struct Curl_easy *data);
void Curl_expire(struct Curl_easy *data, timediff_t milli, expire_id);
```

[↑ Back to docs](multiif_h_docs.md)

### `socket`

```

CURLcode Curl_updatesocket(struct Curl_easy *data);
void Curl_expire(struct Curl_easy *data, timediff_t milli, expire_id);
```

[↑ Back to docs](multiif_h_docs.md)

### `socket_cb`

```
/* Compare the two pollsets to notify the multi_socket API of changes
 * in socket polling, e.g calling multi->socket_cb() with the changes if
 * diff...
```

[↑ Back to docs](multiif_h_docs.md)

### `sockethash`

```
 * sockets we were using is about to be closed. This function will then
 * remove it from the sockethash for this handle to make the multi_socket API
...
```

[↑ Back to docs](multiif_h_docs.md)

### `sockets`

```
 * Used by the connect code to tell the multi_socket code that one of the
 * sockets we were using is about to be closed. This function will then
 * r...
```

[↑ Back to docs](multiif_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multiif_h_docs.md)

### `start`

```

/* the write bits start at bit 16 for the *getsock() bitmap */
#define GETSOCK_WRITEBITSTART 16
```

[↑ Back to docs](multiif_h_docs.md)

### `state`

```

void Curl_multiuse_state(struct Curl_easy *data,
                         int bundlestate); /* use BUNDLE_* defines */
```

[↑ Back to docs](multiif_h_docs.md)

### `streams`

```
/*
 * Add a handle and move it into PERFORM state at once. For pushed streams.
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `struct`

```

CURLcode Curl_updatesocket(struct Curl_easy *data);
void Curl_expire(struct Curl_easy *data, timediff_t milli, expire_id);
```

[↑ Back to docs](multiif_h_docs.md)

### `suitable`

```
/**
 * Borrow the transfer buffer from the multi, suitable
 * for the given transfer `data`. The buffer may only be used in one
```

[↑ Back to docs](multiif_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multiif_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multiif_h_docs.md)

### `tell`

```
 *
 * Used by the connect code to tell the multi_socket code that one of the
 * sockets we were using is about to be closed. This function will then
```

[↑ Back to docs](multiif_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multiif_h_docs.md)

### `that`

```
 *
 * Used by the connect code to tell the multi_socket code that one of the
 * sockets we were using is about to be closed. This function will then
```

[↑ Back to docs](multiif_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multiif_h_docs.md)

### `then`

```
 * Used by the connect code to tell the multi_socket code that one of the
 * sockets we were using is about to be closed. This function will then
 * r...
```

[↑ Back to docs](multiif_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multiif_h_docs.md)

### `timediff_t`

```
CURLcode Curl_updatesocket(struct Curl_easy *data);
void Curl_expire(struct Curl_easy *data, timediff_t milli, expire_id);
void Curl_expire_clear(stru...
```

[↑ Back to docs](multiif_h_docs.md)

### `transfer`

```
/**
 * Borrow the transfer buffer from the multi, suitable
 * for the given transfer `data`. The buffer may only be used in one
```

[↑ Back to docs](multiif_h_docs.md)

### `two`

```

/* Compare the two pollsets to notify the multi_socket API of changes
 * in socket polling, e.g calling multi->socket_cb() with the changes if
```

[↑ Back to docs](multiif_h_docs.md)


## U

### `Used`

```
 *
 * Used by the connect code to tell the multi_socket code that one of the
 * sockets we were using is about to be closed. This function will then
```

[↑ Back to docs](multiif_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `unsigned`

```
/* Return the value of the CURLMOPT_MAX_CONCURRENT_STREAMS option */
unsigned int Curl_multi_max_concurrent_streams(struct Curl_multi *multi);

```

[↑ Back to docs](multiif_h_docs.md)

### `upload`

```
/**
 * Borrow the upload buffer from the multi, suitable
 * for the given transfer `data`. The buffer may only be used in one
```

[↑ Back to docs](multiif_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multiif_h_docs.md)

### `used`

```
 * Borrow the transfer buffer from the multi, suitable
 * for the given transfer `data`. The buffer may only be used in one
 * multi processing of the...
```

[↑ Back to docs](multiif_h_docs.md)

### `using`

```
 * Used by the connect code to tell the multi_socket code that one of the
 * sockets we were using is about to be closed. This function will then
 * r...
```

[↑ Back to docs](multiif_h_docs.md)


## V

### `valid`

```
 * multi before it can be borrowed again.
 * Pointers into the buffer remain only valid as long as it is borrowed.
 *
```

[↑ Back to docs](multiif_h_docs.md)

### `value`

```
bool Curl_multiplex_wanted(const struct Curl_multi *multi);
void Curl_set_in_callback(struct Curl_easy *data, bool value);
bool Curl_is_in_callback(st...
```

[↑ Back to docs](multiif_h_docs.md)

### `version`

```

/* Internal version of curl_multi_init() accepts size parameters for the
   socket, connection and dns hashes */
```

[↑ Back to docs](multiif_h_docs.md)

### `void`

```
CURLcode Curl_updatesocket(struct Curl_easy *data);
void Curl_expire(struct Curl_easy *data, timediff_t milli, expire_id);
void Curl_expire_clear(stru...
```

[↑ Back to docs](multiif_h_docs.md)


## W

### `WARN_UNUSED_RESULT`

```
void Curl_expire_done(struct Curl_easy *data, expire_id id);
CURLMcode Curl_update_timer(struct Curl_multi *multi) WARN_UNUSED_RESULT;
void Curl_attac...
```

[↑ Back to docs](multiif_h_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multiif_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](multiif_h_docs.md)

### `were`

```
 * Used by the connect code to tell the multi_socket code that one of the
 * sockets we were using is about to be closed. This function will then
 * r...
```

[↑ Back to docs](multiif_h_docs.md)

### `when`

```
 * remove it from the sockethash for this handle to make the multi_socket API
 * behave properly, especially for the case when libcurl will create ano...
```

[↑ Back to docs](multiif_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](multiif_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](multiif_h_docs.md)

### `wide`

```
/*
 * Prototypes for library-wide functions provided by multi.c
 */
```

[↑ Back to docs](multiif_h_docs.md)

### `will`

```
 * Used by the connect code to tell the multi_socket code that one of the
 * sockets we were using is about to be closed. This function will then
 * r...
```

[↑ Back to docs](multiif_h_docs.md)

### `with`

```
/* Compare the two pollsets to notify the multi_socket API of changes
 * in socket polling, e.g calling multi->socket_cb() with the changes if
 * diff...
```

[↑ Back to docs](multiif_h_docs.md)

### `without`

```
 *         CURLE_OUT_OF_MEMORy on failure to allocate the buffer,
 *         CURLE_FAILED_INIT if the easy handle is without multi.
 *         CURLE_A...
```

[↑ Back to docs](multiif_h_docs.md)

### `writable`

```

/* set the bit for the given sock number to make the bitmap for writable */
#define GETSOCK_WRITESOCK(x) (1 << (GETSOCK_WRITEBITSTART + (x)))
```

[↑ Back to docs](multiif_h_docs.md)

### `write`

```

/* the write bits start at bit 16 for the *getsock() bitmap */
#define GETSOCK_WRITEBITSTART 16
```

[↑ Back to docs](multiif_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](multiif_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](multiif_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
