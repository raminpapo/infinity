# Keywords Index: mqtt.c

**Source:** `third_party/curl/lib/mqtt.c`
**Total Keywords:** 457

---


## A

### `AAAAGAIN`

```
      if(CURLE_AGAIN == result) {
        infof(data, "EEEE AAAAGAIN");
      }
```

[↑ Back to docs](mqtt_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mqtt_c_docs.md)

### `actions`

```
/* Generic function called by the multi interface to figure out what socket(s)
   to wait for and for what actions during the DOING and PROTOCONNECT
 ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `add`

```

/* add the passwd to the CONNECT packet */
static int add_passwd(const char *passwd, const size_t plen,
```

[↑ Back to docs](mqtt_c_docs.md)

### `add_client_id`

```
/* add client ID to the CONNECT packet */
static int add_client_id(const char *client_id, const size_t client_id_len,
                         char *p...
```

[↑ Back to docs](mqtt_c_docs.md)

### `add_passwd`

```
/* add the passwd to the CONNECT packet */
static int add_passwd(const char *passwd, const size_t plen,
                       char *pkt, const size_t...
```

[↑ Back to docs](mqtt_c_docs.md)

### `add_user`

```
/* add user to the CONNECT packet */
static int add_user(const char *username, const size_t ulen,
                    unsigned char *pkt, const size_t...
```

[↑ Back to docs](mqtt_c_docs.md)

### `added`

```
  /* The plus 2 are for the MSB and LSB describing the length of the string to
   * be added on the payload. Refer to spec 1.5.2 and 1.5.4 */
  if(ule...
```

[↑ Back to docs](mqtt_c_docs.md)

### `alive`

```
  packet[remain_pos + 8] = 0x02;
  /* keep-alive 0 = disabled */
  packet[remain_pos + 9] = 0x00;
```

[↑ Back to docs](mqtt_c_docs.md)

### `allocate`

```
{
  /* allocate the HTTP-specific struct for the Curl_easy, only to survive
     during this request */
```

[↑ Back to docs](mqtt_c_docs.md)

### `allocating`

```

  /* allocating packet */
  if(packetlen > 268435455)
```

[↑ Back to docs](mqtt_c_docs.md)

### `already`

```
/*
 * Called when the first byte was already read.
 */
```

[↑ Back to docs](mqtt_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_c_docs.md)

### `aptr`

```
  /* extracting username from request */
  const char *username = data->state.aptr.user ?
    data->state.aptr.user : "";
```

[↑ Back to docs](mqtt_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_c_docs.md)

### `arg`

```
    if(rc) {
      failf(data, "Username is too large: [%zu]", ulen);
      result = CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](mqtt_c_docs.md)

### `assemble`

```

  /* assemble packet */
  pkt[i++] = MQTT_MSG_PUBLISH;
```

[↑ Back to docs](mqtt_c_docs.md)

### `attach`

```
  ZERO_NULL,                          /* connection_check */
  ZERO_NULL,                          /* attach connection */
  PORT_MQTT,               ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_c_docs.md)


## B

### `back`

```
 */
static CURLcode mqtt_verify_suback(struct Curl_easy *data)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `bad`

```
  if(!payload) {
    DEBUGF(infof(data, "mqtt_publish without payload, return bad arg"));
    return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](mqtt_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mqtt_c_docs.md)

### `bjorn`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Björn Stenberg, <bjorn@haxx.se>
 *
```

[↑ Back to docs](mqtt_c_docs.md)

### `bool`

```

static CURLcode mqtt_do(struct Curl_easy *data, bool *done);
static CURLcode mqtt_done(struct Curl_easy *data,
```

[↑ Back to docs](mqtt_c_docs.md)

### `break`

```
    if(result)
      break;

```

[↑ Back to docs](mqtt_c_docs.md)

### `buf`

```
    return CURLE_OUT_OF_MEMORY;
  Curl_dyn_init(&mq->recvbuf, DYN_MQTT_RECV);
  data->req.p.mqtt = mq;
```

[↑ Back to docs](mqtt_c_docs.md)

### `buffer`

```
  case MQTT_PUB_REMAIN: {
    /* read rest of packet, but no more. Cap to buffer size */
    char buffer[4*1024];
```

[↑ Back to docs](mqtt_c_docs.md)

### `buflen`

```
static size_t mqtt_decode_len(unsigned char *buf,
                              size_t buflen, size_t *lenbytes)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_c_docs.md)

### `byte`

```

  /* 10 length of variable header and 1 the first byte of the fixed header */
  packetlen = payloadlen + 10 + remain_pos + 1;
```

[↑ Back to docs](mqtt_c_docs.md)

### `bytecount`

```
    Curl_pgrsSetDownloadSize(data, remlen);
    data->req.bytecount = 0;
    data->req.size = remlen;
```

[↑ Back to docs](mqtt_c_docs.md)

### `bytes`

```

static CURLcode mqtt_recv_atleast(struct Curl_easy *data, size_t nbytes)
{
```

[↑ Back to docs](mqtt_c_docs.md)


## C

### `CLIENTWRITE_BODY`

```
    /* if QoS is set, message contains packet id */
    result = Curl_client_write(data, CLIENTWRITE_BODY, buffer, nread);
    if(result)
```

[↑ Back to docs](mqtt_c_docs.md)

### `CONNACK`

```
#define MQTT_MSG_CONNECT   0x10
#define MQTT_MSG_CONNACK   0x20
#define MQTT_MSG_PUBLISH   0x30
```

[↑ Back to docs](mqtt_c_docs.md)

### `CONNECT`

```

#define MQTT_MSG_CONNECT   0x10
#define MQTT_MSG_CONNACK   0x20
```

[↑ Back to docs](mqtt_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_c_docs.md)

### `CURLE_AGAIN`

```
  }
  return (rlen >= nbytes)? CURLE_OK : CURLE_AGAIN;
}
```

[↑ Back to docs](mqtt_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
    DEBUGF(infof(data, "mqtt_publish without payload, return bad arg"));
    return CURLE_BAD_FUNCTION_ARGUMENT;
  }
```

[↑ Back to docs](mqtt_c_docs.md)

### `CURLE_FILESIZE_EXCEEDED`

```
      failf(data, "Maximum file size exceeded");
      result = CURLE_FILESIZE_EXCEEDED;
      goto end;
```

[↑ Back to docs](mqtt_c_docs.md)

### `CURLE_OK`

```
  data->req.p.mqtt = mq;
  return CURLE_OK;
}
```

[↑ Back to docs](mqtt_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!mq)
    return CURLE_OUT_OF_MEMORY;
  Curl_dyn_init(&mq->recvbuf, DYN_MQTT_RECV);
```

[↑ Back to docs](mqtt_c_docs.md)

### `CURLE_PARTIAL_FILE`

```
      infof(data, "server disconnected");
      result = CURLE_PARTIAL_FILE;
      goto end;
```

[↑ Back to docs](mqtt_c_docs.md)

### `CURLE_RECV_ERROR`

```
      *done = TRUE;
      result = CURLE_RECV_ERROR;
      break;
```

[↑ Back to docs](mqtt_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
  char *path = data->state.up.path;
  CURLcode result = CURLE_URL_MALFORMAT;
  if(strlen(path) > 1) {
```

[↑ Back to docs](mqtt_c_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```
  if(packetlen > 268435455)
    return CURLE_WEIRD_SERVER_REPLY;
  packet = malloc(packetlen);
```

[↑ Back to docs](mqtt_c_docs.md)

### `CURLINFO_HEADER_IN`

```
  ptr = Curl_dyn_ptr(&mq->recvbuf);
  Curl_debug(data, CURLINFO_HEADER_IN, ptr, MQTT_CONNACK_LEN);

```

[↑ Back to docs](mqtt_c_docs.md)

### `CURLINFO_HEADER_OUT`

```
    return result;
  Curl_debug(data, CURLINFO_HEADER_OUT, buf, (size_t)n);
  if(len != n) {
```

[↑ Back to docs](mqtt_c_docs.md)

### `CURLPROTO_MQTT`

```
  PORT_MQTT,                          /* defport */
  CURLPROTO_MQTT,                     /* protocol */
  CURLPROTO_MQTT,                     /* fami...
```

[↑ Back to docs](mqtt_c_docs.md)

### `CURL_DISABLE_MQTT`

```

#ifndef CURL_DISABLE_MQTT

```

[↑ Back to docs](mqtt_c_docs.md)

### `CURLcode`

```

static CURLcode mqtt_do(struct Curl_easy *data, bool *done);
static CURLcode mqtt_done(struct Curl_easy *data,
```

[↑ Back to docs](mqtt_c_docs.md)

### `Called`

```
/*
 * Called when the first byte was already read.
 */
```

[↑ Back to docs](mqtt_c_docs.md)

### `Cap`

```
  case MQTT_PUB_REMAIN: {
    /* read rest of packet, but no more. Cap to buffer size */
    char buffer[4*1024];
```

[↑ Back to docs](mqtt_c_docs.md)

### `CleanSession`

```
  packet[remain_pos + 7] = 0x04;
  /* CONNECT flag: CleanSession */
  packet[remain_pos + 8] = 0x02;
```

[↑ Back to docs](mqtt_c_docs.md)

### `Client`

```
  if(rc) {
    failf(data, "Client ID length mismatched: [%zu]", strlen(client_id));
    result = CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](mqtt_c_docs.md)

### `Connection`

```
    else if(!nread) {
      failf(data, "Connection disconnected");
      *done = TRUE;
```

[↑ Back to docs](mqtt_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Björn Stenberg, <bjorn@haxx.se>
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_client_write`

```
    /* if QoS is set, message contains packet id */
    result = Curl_client_write(data, CLIENTWRITE_BODY, buffer, nread);
    if(result)
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_debug`

```
    return result;
  Curl_debug(data, CURLINFO_HEADER_OUT, buf, (size_t)n);
  if(len != n) {
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_dyn_addn`

```
    DEBUGASSERT(nread >= 0);
    if(Curl_dyn_addn(&mq->recvbuf, readbuf, (size_t)nread))
      return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_dyn_free`

```
  Curl_safefree(mq->sendleftovers);
  Curl_dyn_free(&mq->recvbuf);
  return result;
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_dyn_init`

```
    return CURLE_OUT_OF_MEMORY;
  Curl_dyn_init(&mq->recvbuf, DYN_MQTT_RECV);
  data->req.p.mqtt = mq;
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_dyn_len`

```
  struct MQTT *mq = data->req.p.mqtt;
  size_t rlen = Curl_dyn_len(&mq->recvbuf);
  CURLcode result;
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_dyn_ptr`

```
  DEBUGASSERT(Curl_dyn_len(&mq->recvbuf) >= MQTT_CONNACK_LEN);
  ptr = Curl_dyn_ptr(&mq->recvbuf);
  Curl_debug(data, CURLINFO_HEADER_IN, ptr, MQTT_CO...
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_dyn_reset`

```
  if(rlen <= nbytes)
    Curl_dyn_reset(&mq->recvbuf);
  else
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_dyn_tail`

```
  else
    Curl_dyn_tail(&mq->recvbuf, rlen - nbytes);
}
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_easy`

```

static CURLcode mqtt_do(struct Curl_easy *data, bool *done);
static CURLcode mqtt_done(struct Curl_easy *data,
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_mqtt = {
  "mqtt",                             /* scheme */
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_handler_mqtt`

```

const struct Curl_handler Curl_handler_mqtt = {
  "mqtt",                             /* scheme */
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_memdup`

```
    size_t nsend = len - n;
    char *sendleftovers = Curl_memdup(&buf[n], nsend);
    if(!sendleftovers)
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_pgrsSetDownloadSize`

```
    }
    Curl_pgrsSetDownloadSize(data, remlen);
    data->req.bytecount = 0;
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_rand_alnum`

```

  result = Curl_rand_alnum(data, (unsigned char *)&client_id[clen],
                           MQTT_CLIENTID_LEN - clen + 1);
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_safefree`

```
    free(packet);
  Curl_safefree(data->state.aptr.user);
  Curl_safefree(data->state.aptr.passwd);
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_urldecode`

```
  if(strlen(path) > 1) {
    result = Curl_urldecode(path + 1, 0, topic, topiclen, REJECT_NADA);
    if(!result && (*topiclen > 0xffff)) {
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_xfer_recv`

```
    DEBUGASSERT(nbytes - rlen < sizeof(readbuf));
    result = Curl_xfer_recv(data, (char *)readbuf, nbytes - rlen, &nread);
    if(result)
```

[↑ Back to docs](mqtt_c_docs.md)

### `Curl_xfer_send`

```
  size_t n;
  result = Curl_xfer_send(data, buf, len, &n);
  if(result)
```

[↑ Back to docs](mqtt_c_docs.md)

### `called`

```

/* Generic function called by the multi interface to figure out what socket(s)
   to wait for and for what actions during the DOING and PROTOCONNECT
```

[↑ Back to docs](mqtt_c_docs.md)

### `calloc`

```

  mq = calloc(1, sizeof(struct MQTT));
  if(!mq)
```

[↑ Back to docs](mqtt_c_docs.md)

### `case`

```
MQTT_SUBACK_COMING:
  case MQTT_SUBACK_COMING:
    result = mqtt_verify_suback(data);
```

[↑ Back to docs](mqtt_c_docs.md)

### `change`

```

/* The only way to change state */
static void mqstate(struct Curl_easy *data,
```

[↑ Back to docs](mqtt_c_docs.md)

### `char`

```
static CURLcode mqtt_send(struct Curl_easy *data,
                          char *buf, size_t len)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `clen`

```
  char client_id[MQTT_CLIENTID_LEN + 1] = "curl";
  const size_t clen = strlen("curl");
  char *packet = NULL;
```

[↑ Back to docs](mqtt_c_docs.md)

### `client`

```

/* add client ID to the CONNECT packet */
static int add_client_id(const char *client_id, const size_t client_id_len,
```

[↑ Back to docs](mqtt_c_docs.md)

### `client_id`

```
/* add client ID to the CONNECT packet */
static int add_client_id(const char *client_id, const size_t client_id_len,
                         char *p...
```

[↑ Back to docs](mqtt_c_docs.md)

### `client_id_len`

```
/* add client ID to the CONNECT packet */
static int add_client_id(const char *client_id, const size_t client_id_len,
                         char *p...
```

[↑ Back to docs](mqtt_c_docs.md)

### `conn`

```
static CURLcode mqtt_doing(struct Curl_easy *data, bool *done);
static int mqtt_getsock(struct Curl_easy *data, struct connectdata *conn,
            ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `conn_flags_pos`

```
  /* magic number that need to be set properly */
  const size_t conn_flags_pos = remain_pos + 8;
  if(plen > 0xffff)
```

[↑ Back to docs](mqtt_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                          /* do_more */
  ZERO_NULL,                          /* connect_it */
  ZERO_NULL,                          /* co...
```

[↑ Back to docs](mqtt_c_docs.md)

### `connectdata`

```
static CURLcode mqtt_doing(struct Curl_easy *data, bool *done);
static int mqtt_getsock(struct Curl_easy *data, struct connectdata *conn,
            ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `connecting`

```
  ZERO_NULL,                          /* connect_it */
  ZERO_NULL,                          /* connecting */
  mqtt_doing,                         /*...
```

[↑ Back to docs](mqtt_c_docs.md)

### `connection`

```
  "mqtt",                             /* scheme */
  mqtt_setup_conn,                    /* setup_connection */
  mqtt_do,                            ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `connection_check`

```
  ZERO_NULL,                          /* write_resp_hd */
  ZERO_NULL,                          /* connection_check */
  ZERO_NULL,                   ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `const`

```

const struct Curl_handler Curl_handler_mqtt = {
  "mqtt",                             /* scheme */
```

[↑ Back to docs](mqtt_c_docs.md)

### `contains`

```

    /* if QoS is set, message contains packet id */
    result = Curl_client_write(data, CLIENTWRITE_BODY, buffer, nread);
```

[↑ Back to docs](mqtt_c_docs.md)

### `control`

```
  n = mqtt_encode_len((char *)encodedsize, packetlen);
  packetlen += n + 1; /* add one for the control packet type byte */

```

[↑ Back to docs](mqtt_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mqtt_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_c_docs.md)

### `curl0123abcd`

```
#define MQTT_SUBACK_LEN 3
#define MQTT_CLIENTID_LEN 12 /* "curl0123abcd" */

```

[↑ Back to docs](mqtt_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "multiif.h"
```

[↑ Back to docs](mqtt_c_docs.md)

### `curl_off_t`

```
  char encodedbytes[4];
  curl_off_t postfieldsize = data->set.postfieldsize;

```

[↑ Back to docs](mqtt_c_docs.md)

### `curl_printf`

```
#include "warnless.h"
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](mqtt_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](mqtt_c_docs.md)

### `curl_socket_t`

```
static int mqtt_getsock(struct Curl_easy *data, struct connectdata *conn,
                        curl_socket_t *sock);
static CURLcode mqtt_setup_con...
```

[↑ Back to docs](mqtt_c_docs.md)


## D

### `DEBUGASSERT`

```
  (void)conn;
  DEBUGASSERT(data->req.p.mqtt == NULL);

```

[↑ Back to docs](mqtt_c_docs.md)

### `DEBUGBUILD`

```

#ifdef DEBUGBUILD
static const char *statenames[]={
```

[↑ Back to docs](mqtt_c_docs.md)

### `DEBUGF`

```
  if(!payload) {
    DEBUGF(infof(data, "mqtt_publish without payload, return bad arg"));
    return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](mqtt_c_docs.md)

### `DISCONNECT`

```
#define MQTT_MSG_SUBACK    0x90
#define MQTT_MSG_DISCONNECT 0xe0

```

[↑ Back to docs](mqtt_c_docs.md)

### `DOING`

```
/* Generic function called by the multi interface to figure out what socket(s)
   to wait for and for what actions during the DOING and PROTOCONNECT
 ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `DYN_MQTT_RECV`

```
    return CURLE_OUT_OF_MEMORY;
  Curl_dyn_init(&mq->recvbuf, DYN_MQTT_RECV);
  data->req.p.mqtt = mq;
```

[↑ Back to docs](mqtt_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Björn Stenberg, <bjorn@haxx.se>
```

[↑ Back to docs](mqtt_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Björn Stenberg, <bjorn@haxx.se>
```

[↑ Back to docs](mqtt_c_docs.md)

### `data`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](mqtt_c_docs.md)

### `declarations`

```
/*
 * Forward declarations.
 */
```

[↑ Back to docs](mqtt_c_docs.md)

### `default`

```
  }
  default:
    DEBUGASSERT(NULL); /* illegal state */
```

[↑ Back to docs](mqtt_c_docs.md)

### `define`

```

#define MQTT_MSG_CONNECT   0x10
#define MQTT_MSG_CONNACK   0x20
```

[↑ Back to docs](mqtt_c_docs.md)

### `defport`

```
  ZERO_NULL,                          /* attach connection */
  PORT_MQTT,                          /* defport */
  CURLPROTO_MQTT,                   ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_c_docs.md)

### `describing`

```
  payloadlen = ulen + plen + MQTT_CLIENTID_LEN + 2;
  /* The plus 2 are for the MSB and LSB describing the length of the string to
   * be added on th...
```

[↑ Back to docs](mqtt_c_docs.md)

### `disabled`

```
  packet[remain_pos + 8] = 0x02;
  /* keep-alive 0 = disabled */
  packet[remain_pos + 9] = 0x00;
```

[↑ Back to docs](mqtt_c_docs.md)

### `disconnect`

```
  ZERO_NULL,                          /* perform_getsock */
  ZERO_NULL,                          /* disconnect */
  ZERO_NULL,                       ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `disconnected`

```
    if(!nread) {
      infof(data, "server disconnected");
      result = CURLE_PARTIAL_FILE;
```

[↑ Back to docs](mqtt_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mqtt_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_c_docs.md)

### `do_it`

```
  mqtt_setup_conn,                    /* setup_connection */
  mqtt_do,                            /* do_it */
  mqtt_done,                          /...
```

[↑ Back to docs](mqtt_c_docs.md)

### `do_more`

```
  mqtt_done,                          /* done */
  ZERO_NULL,                          /* do_more */
  ZERO_NULL,                          /* connect_...
```

[↑ Back to docs](mqtt_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_c_docs.md)

### `doing`

```
                          CURLcode status, bool premature);
static CURLcode mqtt_doing(struct Curl_easy *data, bool *done);
static int mqtt_getsock(st...
```

[↑ Back to docs](mqtt_c_docs.md)

### `doing_getsock`

```
  ZERO_NULL,                          /* proto_getsock */
  mqtt_getsock,                       /* doing_getsock */
  ZERO_NULL,                      ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `domore_getsock`

```
  mqtt_getsock,                       /* doing_getsock */
  ZERO_NULL,                          /* domore_getsock */
  ZERO_NULL,                     ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `done`

```

static CURLcode mqtt_do(struct Curl_easy *data, bool *done);
static CURLcode mqtt_done(struct Curl_easy *data,
```

[↑ Back to docs](mqtt_c_docs.md)

### `during`

```
  /* allocate the HTTP-specific struct for the Curl_easy, only to survive
     during this request */
  struct MQTT *mq;
```

[↑ Back to docs](mqtt_c_docs.md)


## E

### `EEEE`

```
      if(CURLE_AGAIN == result) {
        infof(data, "EEEE AAAAGAIN");
      }
```

[↑ Back to docs](mqtt_c_docs.md)

### `Error`

```
  if(result) {
    failf(data, "Error %d sending MQTT CONNECT request", result);
    return result;
```

[↑ Back to docs](mqtt_c_docs.md)

### `Expected`

```
  if(ptr[0] != 0x00 || ptr[1] != 0x00) {
    failf(data, "Expected %02x%02x but got %02x%02x",
          0x00, 0x00, ptr[0], ptr[1]);
```

[↑ Back to docs](mqtt_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mqtt_c_docs.md)

### `else`

```
  }
  else {
    mq->sendleftovers = NULL;
```

[↑ Back to docs](mqtt_c_docs.md)

### `encode`

```

static int mqtt_encode_len(char *buf, size_t len)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `encoded`

```
  for(i = 0; (len > 0) && (i<4); i++) {
    unsigned char encoded;
    encoded = len % 0x80;
```

[↑ Back to docs](mqtt_c_docs.md)

### `encodedbytes`

```
  size_t encodelen;
  char encodedbytes[4];
  curl_off_t postfieldsize = data->set.postfieldsize;
```

[↑ Back to docs](mqtt_c_docs.md)

### `encodedsize`

```
  size_t packetlen;
  char encodedsize[4];
  size_t n;
```

[↑ Back to docs](mqtt_c_docs.md)

### `encodelen`

```
  size_t remaininglength;
  size_t encodelen;
  char encodedbytes[4];
```

[↑ Back to docs](mqtt_c_docs.md)

### `end`

```
#include "transfer.h"
#include "sendf.h"
#include "progress.h"
```

[↑ Back to docs](mqtt_c_docs.md)

### `endif`

```
};
#endif

```

[↑ Back to docs](mqtt_c_docs.md)

### `ends`

```
  memcpy(&packet[1], remain, remain_pos);
  /* Fixed header ends */

```

[↑ Back to docs](mqtt_c_docs.md)

### `enum`

```
static void mqstate(struct Curl_easy *data,
                    enum mqttstate state,
                    enum mqttstate nextstate) /* used if state =...
```

[↑ Back to docs](mqtt_c_docs.md)

### `escape`

```
#include "url.h"
#include "escape.h"
#include "warnless.h"
```

[↑ Back to docs](mqtt_c_docs.md)

### `exceeded`

```
       (curl_off_t)remlen > data->set.max_filesize) {
      failf(data, "Maximum file size exceeded");
      result = CURLE_FILESIZE_EXCEEDED;
```

[↑ Back to docs](mqtt_c_docs.md)

### `expecting`

```
  case MQTT_PUBWAIT:
    /* we are expecting PUBLISH or SUBACK */
    packet = mq->firstbyte & 0xf0;
```

[↑ Back to docs](mqtt_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mqtt_c_docs.md)

### `extracting`

```

  /* extracting username from request */
  const char *username = data->state.aptr.user ?
```

[↑ Back to docs](mqtt_c_docs.md)


## F

### `FALLTHROUGH`

```
    mq->npacket = remlen; /* get this many bytes */
    FALLTHROUGH();
  case MQTT_PUB_REMAIN: {
```

[↑ Back to docs](mqtt_c_docs.md)

### `FALSE`

```
  CURLcode result = CURLE_OK;
  *done = FALSE; /* unconditionally */

```

[↑ Back to docs](mqtt_c_docs.md)

### `FIRST`

```
  (void)data;
  sock[0] = conn->sock[FIRSTSOCKET];
  return GETSOCK_READSOCK(FIRSTSOCKET);
```

[↑ Back to docs](mqtt_c_docs.md)

### `FIRSTSOCKET`

```
  (void)data;
  sock[0] = conn->sock[FIRSTSOCKET];
  return GETSOCK_READSOCK(FIRSTSOCKET);
```

[↑ Back to docs](mqtt_c_docs.md)

### `Fixed`

```
{
  /* Fixed header starts */
  /* packet type */
```

[↑ Back to docs](mqtt_c_docs.md)

### `Forgot`

```
  else
    failf(data, "No MQTT topic found. Forgot to URL encode it?");

```

[↑ Back to docs](mqtt_c_docs.md)

### `Forward`

```
/*
 * Forward declarations.
 */
```

[↑ Back to docs](mqtt_c_docs.md)

### `fail`

```
  if(rc) {
    failf(data, "Client ID length mismatched: [%zu]", strlen(client_id));
    result = CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](mqtt_c_docs.md)

### `failf`

```
  if(rc) {
    failf(data, "Client ID length mismatched: [%zu]", strlen(client_id));
    result = CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](mqtt_c_docs.md)

### `family`

```
  CURLPROTO_MQTT,                     /* protocol */
  CURLPROTO_MQTT,                     /* family */
  PROTOPT_NONE                        /* flags...
```

[↑ Back to docs](mqtt_c_docs.md)

### `field`

```
  packet[0] = MQTT_MSG_CONNECT;
  /* remaining length field */
  memcpy(&packet[1], remain, remain_pos);
```

[↑ Back to docs](mqtt_c_docs.md)

### `figure`

```

/* Generic function called by the multi interface to figure out what socket(s)
   to wait for and for what actions during the DOING and PROTOCONNECT
```

[↑ Back to docs](mqtt_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_c_docs.md)

### `first`

```

  /* 10 length of variable header and 1 the first byte of the fixed header */
  packetlen = payloadlen + 10 + remain_pos + 1;
```

[↑ Back to docs](mqtt_c_docs.md)

### `firstbyte`

```
    /* we are expecting PUBLISH or SUBACK */
    packet = mq->firstbyte & 0xf0;
    if(packet == MQTT_MSG_PUBLISH)
```

[↑ Back to docs](mqtt_c_docs.md)

### `fixed`

```

  /* 10 length of variable header and 1 the first byte of the fixed header */
  packetlen = payloadlen + 10 + remain_pos + 1;
```

[↑ Back to docs](mqtt_c_docs.md)

### `flag`

```
  CURLPROTO_MQTT,                     /* family */
  PROTOPT_NONE                        /* flags */
};
```

[↑ Back to docs](mqtt_c_docs.md)

### `flags`

```
  CURLPROTO_MQTT,                     /* family */
  PROTOPT_NONE                        /* flags */
};
```

[↑ Back to docs](mqtt_c_docs.md)

### `for`

```
  ZERO_NULL,                          /* domore_getsock */
  ZERO_NULL,                          /* perform_getsock */
  ZERO_NULL,                   ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `found`

```
  else
    failf(data, "No MQTT topic found. Forgot to URL encode it?");

```

[↑ Back to docs](mqtt_c_docs.md)

### `free`

```
  if(packet)
    free(packet);
  Curl_safefree(data->state.aptr.user);
```

[↑ Back to docs](mqtt_c_docs.md)

### `from`

```

  /* extracting username from request */
  const char *username = data->state.aptr.user ?
```

[↑ Back to docs](mqtt_c_docs.md)

### `function`

```

/* Generic function called by the multi interface to figure out what socket(s)
   to wait for and for what actions during the DOING and PROTOCONNECT
```

[↑ Back to docs](mqtt_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](mqtt_c_docs.md)


## G

### `GETSOCK_READSOCK`

```
  sock[0] = conn->sock[FIRSTSOCKET];
  return GETSOCK_READSOCK(FIRSTSOCKET);
}
```

[↑ Back to docs](mqtt_c_docs.md)

### `Generic`

```

/* Generic function called by the multi interface to figure out what socket(s)
   to wait for and for what actions during the DOING and PROTOCONNECT
```

[↑ Back to docs](mqtt_c_docs.md)

### `Got`

```
    else if(packet == MQTT_MSG_DISCONNECT) {
      infof(data, "Got DISCONNECT");
      *done = TRUE;
```

[↑ Back to docs](mqtt_c_docs.md)

### `get`

```
static CURLcode mqtt_doing(struct Curl_easy *data, bool *done);
static int mqtt_getsock(struct Curl_easy *data, struct connectdata *conn,
            ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `getting`

```

  /* getting how much occupy the remain length */
  remain_pos = mqtt_encode_len(remain, payloadlen + 10);
```

[↑ Back to docs](mqtt_c_docs.md)

### `got`

```
    result = CURLE_WEIRD_SERVER_REPLY;
    goto end;
  }
```

[↑ Back to docs](mqtt_c_docs.md)

### `goto`

```
    result = CURLE_WEIRD_SERVER_REPLY;
    goto end;
  }
```

[↑ Back to docs](mqtt_c_docs.md)


## H

### `HTTP`

```
{
  /* allocate the HTTP-specific struct for the Curl_easy, only to survive
     during this request */
```

[↑ Back to docs](mqtt_c_docs.md)

### `HTTPREQ_POST`

```

    if(data->state.httpreq == HTTPREQ_POST) {
      result = mqtt_publish(data);
```

[↑ Back to docs](mqtt_c_docs.md)

### `handled`

```
  default:
    failf(data, "State not handled yet");
    *done = TRUE;
```

[↑ Back to docs](mqtt_c_docs.md)

### `handler`

```
/*
 * MQTT protocol handler.
 */
```

[↑ Back to docs](mqtt_c_docs.md)

### `has`

```

  packetlen = topiclen + 5; /* packetid + topic (has a two byte length field)
                               + 2 bytes topic length + QoS byte */
```

[↑ Back to docs](mqtt_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Björn Stenberg, <bjorn@haxx.se>
```

[↑ Back to docs](mqtt_c_docs.md)

### `header`

```
{
  /* Fixed header starts */
  /* packet type */
```

[↑ Back to docs](mqtt_c_docs.md)

### `how`

```

  /* getting how much occupy the remain length */
  remain_pos = mqtt_encode_len(remain, payloadlen + 10);
```

[↑ Back to docs](mqtt_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_c_docs.md)

### `httpreq`

```

    if(data->state.httpreq == HTTPREQ_POST) {
      result = mqtt_publish(data);
```

[↑ Back to docs](mqtt_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mqtt_c_docs.md)

### `ifdef`

```

#ifdef DEBUGBUILD
static const char *statenames[]={
```

[↑ Back to docs](mqtt_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_MQTT

```

[↑ Back to docs](mqtt_c_docs.md)

### `illegal`

```
  default:
    DEBUGASSERT(NULL); /* illegal state */
    result = CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](mqtt_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mqtt_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](mqtt_c_docs.md)

### `infof`

```
  }
  infof(data, "Using client id '%s'", client_id);

```

[↑ Back to docs](mqtt_c_docs.md)

### `init_connpack`

```
/* Set initial values of CONNECT packet */
static int init_connpack(char *packet, char *remain, int remain_pos)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `initial`

```

/* Set initial values of CONNECT packet */
static int init_connpack(char *packet, char *remain, int remain_pos)
```

[↑ Back to docs](mqtt_c_docs.md)

### `int`

```
#include "warnless.h"
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](mqtt_c_docs.md)

### `interface`

```

/* Generic function called by the multi interface to figure out what socket(s)
   to wait for and for what actions during the DOING and PROTOCONNECT
```

[↑ Back to docs](mqtt_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mqtt_c_docs.md)

### `keep`

```
  packet[remain_pos + 8] = 0x02;
  /* keep-alive 0 = disabled */
  packet[remain_pos + 9] = 0x00;
```

[↑ Back to docs](mqtt_c_docs.md)


## L

### `LSB`

```
  payloadlen = ulen + plen + MQTT_CLIENTID_LEN + 2;
  /* The plus 2 are for the MSB and LSB describing the length of the string to
   * be added on th...
```

[↑ Back to docs](mqtt_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mqtt_c_docs.md)

### `large`

```
    if(rc) {
      failf(data, "Username is too large: [%zu]", ulen);
      result = CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](mqtt_c_docs.md)

### `last`

```

/* The last #include file should be: */
#include "memdebug.h"
```

[↑ Back to docs](mqtt_c_docs.md)

### `len`

```
static CURLcode mqtt_send(struct Curl_easy *data,
                          char *buf, size_t len)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `lenbytes`

```
static size_t mqtt_decode_len(unsigned char *buf,
                              size_t buflen, size_t *lenbytes)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `length`

```

  /* length of password provided */
  pkt[start] = (char)((plen >> 8) & 0xFF);
```

[↑ Back to docs](mqtt_c_docs.md)

### `level`

```
  packet[remain_pos + 6] = 'T';
  /* protocol level */
  packet[remain_pos + 7] = 0x04;
```

[↑ Back to docs](mqtt_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_c_docs.md)

### `long`

```
    if(!result && (*topiclen > 0xffff)) {
      failf(data, "Too long MQTT topic");
      result = CURLE_URL_MALFORMAT;
```

[↑ Back to docs](mqtt_c_docs.md)


## M

### `MQTT`

```

#ifndef CURL_DISABLE_MQTT

```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_CLIENTID_LEN`

```
#define MQTT_SUBACK_LEN 3
#define MQTT_CLIENTID_LEN 12 /* "curl0123abcd" */

```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_CONNACK`

```

#define MQTT_CONNACK_LEN 2
#define MQTT_SUBACK_LEN 3
```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_CONNACK_LEN`

```

#define MQTT_CONNACK_LEN 2
#define MQTT_SUBACK_LEN 3
```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_FIRST`

```
static const char *statenames[]={
  "MQTT_FIRST",
  "MQTT_REMAINING_LENGTH",
```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_MSG_CONNACK`

```
#define MQTT_MSG_CONNECT   0x10
#define MQTT_MSG_CONNACK   0x20
#define MQTT_MSG_PUBLISH   0x30
```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_MSG_CONNECT`

```

#define MQTT_MSG_CONNECT   0x10
#define MQTT_MSG_CONNACK   0x20
```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_MSG_DISCONNECT`

```
#define MQTT_MSG_SUBACK    0x90
#define MQTT_MSG_DISCONNECT 0xe0

```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_MSG_PUBLISH`

```
#define MQTT_MSG_CONNACK   0x20
#define MQTT_MSG_PUBLISH   0x30
#define MQTT_MSG_SUBSCRIBE 0x82
```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_MSG_SUBACK`

```
#define MQTT_MSG_SUBSCRIBE 0x82
#define MQTT_MSG_SUBACK    0x90
#define MQTT_MSG_DISCONNECT 0xe0
```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_MSG_SUBSCRIBE`

```
#define MQTT_MSG_PUBLISH   0x30
#define MQTT_MSG_SUBSCRIBE 0x82
#define MQTT_MSG_SUBACK    0x90
```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_NOSTATE`

```
    if(packet == MQTT_MSG_PUBLISH)
      mqstate(data, MQTT_PUB_REMAIN, MQTT_NOSTATE);
    else if(packet == MQTT_MSG_SUBACK) {
```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_PUBWAIT`

```
  "MQTT_SUBACK_COMING",
  "MQTT_PUBWAIT",
  "MQTT_PUB_REMAIN",
```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_PUB_REMAIN`

```
  "MQTT_PUBWAIT",
  "MQTT_PUB_REMAIN",

```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_REMAINING_LENGTH`

```
  "MQTT_FIRST",
  "MQTT_REMAINING_LENGTH",
  "MQTT_CONNACK",
```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_SUBACK`

```
#define MQTT_CONNACK_LEN 2
#define MQTT_SUBACK_LEN 3
#define MQTT_CLIENTID_LEN 12 /* "curl0123abcd" */
```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_SUBACK_COMING`

```
  "MQTT_SUBACK",
  "MQTT_SUBACK_COMING",
  "MQTT_PUBWAIT",
```

[↑ Back to docs](mqtt_c_docs.md)

### `MQTT_SUBACK_LEN`

```
#define MQTT_CONNACK_LEN 2
#define MQTT_SUBACK_LEN 3
#define MQTT_CLIENTID_LEN 12 /* "curl0123abcd" */
```

[↑ Back to docs](mqtt_c_docs.md)

### `MSB`

```
  payloadlen = ulen + plen + MQTT_CLIENTID_LEN + 2;
  /* The plus 2 are for the MSB and LSB describing the length of the string to
   * be added on th...
```

[↑ Back to docs](mqtt_c_docs.md)

### `Maximum`

```
       (curl_off_t)remlen > data->set.max_filesize) {
      failf(data, "Maximum file size exceeded");
      result = CURLE_FILESIZE_EXCEEDED;
```

[↑ Back to docs](mqtt_c_docs.md)

### `magic`

```
{
  /* magic number that need to be set properly */
  const size_t conn_flags_pos = remain_pos + 8;
```

[↑ Back to docs](mqtt_c_docs.md)

### `malloc`

```
    return CURLE_WEIRD_SERVER_REPLY;
  packet = malloc(packetlen);
  if(!packet)
```

[↑ Back to docs](mqtt_c_docs.md)

### `many`

```
    data->req.size = remlen;
    mq->npacket = remlen; /* get this many bytes */
    FALLTHROUGH();
```

[↑ Back to docs](mqtt_c_docs.md)

### `max_filesize`

```
    infof(data, "Remaining length: %zu bytes", remlen);
    if(data->set.max_filesize &&
       (curl_off_t)remlen > data->set.max_filesize) {
```

[↑ Back to docs](mqtt_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_c_docs.md)

### `memcpy`

```
  pkt[start + 1] = (char)(plen & 0xFF);
  memcpy(&pkt[start + 2], passwd, plen);
  return 0;
```

[↑ Back to docs](mqtt_c_docs.md)

### `memdebug`

```
/* The last #include file should be: */
#include "memdebug.h"

```

[↑ Back to docs](mqtt_c_docs.md)

### `memset`

```
    return CURLE_OUT_OF_MEMORY;
  memset(packet, 0, packetlen);

```

[↑ Back to docs](mqtt_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_c_docs.md)

### `message`

```

    /* if QoS is set, message contains packet id */
    result = Curl_client_write(data, CLIENTWRITE_BODY, buffer, nread);
```

[↑ Back to docs](mqtt_c_docs.md)

### `mismatched`

```
  if(rc) {
    failf(data, "Client ID length mismatched: [%zu]", strlen(client_id));
    result = CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](mqtt_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_c_docs.md)

### `more`

```
  mqtt_done,                          /* done */
  ZERO_NULL,                          /* do_more */
  ZERO_NULL,                          /* connect_...
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqstate`

```
/* The only way to change state */
static void mqstate(struct Curl_easy *data,
                    enum mqttstate state,
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt`

```
#include "progress.h"
#include "mqtt.h"
#include "select.h"
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_conn`

```

static CURLcode mqtt_connect(struct Curl_easy *data)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_connect`

```

static CURLcode mqtt_connect(struct Curl_easy *data)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_decode_len`

```

static size_t mqtt_decode_len(unsigned char *buf,
                              size_t buflen, size_t *lenbytes)
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_disconnect`

```

static CURLcode mqtt_disconnect(struct Curl_easy *data)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_do`

```

static CURLcode mqtt_do(struct Curl_easy *data, bool *done);
static CURLcode mqtt_done(struct Curl_easy *data,
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_doing`

```
                          CURLcode status, bool premature);
static CURLcode mqtt_doing(struct Curl_easy *data, bool *done);
static int mqtt_getsock(st...
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_done`

```
static CURLcode mqtt_do(struct Curl_easy *data, bool *done);
static CURLcode mqtt_done(struct Curl_easy *data,
                          CURLcode stat...
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_encode_len`

```

static int mqtt_encode_len(char *buf, size_t len)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_get_topic`

```

static CURLcode mqtt_get_topic(struct Curl_easy *data,
                               char **topic, size_t *topiclen)
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_getsock`

```
static CURLcode mqtt_doing(struct Curl_easy *data, bool *done);
static int mqtt_getsock(struct Curl_easy *data, struct connectdata *conn,
            ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_publish`

```

static CURLcode mqtt_publish(struct Curl_easy *data)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_read_publish`

```

static CURLcode mqtt_read_publish(struct Curl_easy *data, bool *done)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_recv_atleast`

```

static CURLcode mqtt_recv_atleast(struct Curl_easy *data, size_t nbytes)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_recv_consume`

```

static void mqtt_recv_consume(struct Curl_easy *data, size_t nbytes)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_send`

```

static CURLcode mqtt_send(struct Curl_easy *data,
                          char *buf, size_t len)
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_setup_conn`

```
                        curl_socket_t *sock);
static CURLcode mqtt_setup_conn(struct Curl_easy *data,
                                struct connectda...
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_subscribe`

```

static CURLcode mqtt_subscribe(struct Curl_easy *data)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_verify_connack`

```

static CURLcode mqtt_verify_connack(struct Curl_easy *data)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqtt_verify_suback`

```
 */
static CURLcode mqtt_verify_suback(struct Curl_easy *data)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `mqttstate`

```
static void mqstate(struct Curl_easy *data,
                    enum mqttstate state,
                    enum mqttstate nextstate) /* used if state =...
```

[↑ Back to docs](mqtt_c_docs.md)

### `much`

```

  /* getting how much occupy the remain length */
  remain_pos = mqtt_encode_len(remain, payloadlen + 10);
```

[↑ Back to docs](mqtt_c_docs.md)

### `mult`

```
#include "curl_memory.h"
#include "multiif.h"
#include "rand.h"
```

[↑ Back to docs](mqtt_c_docs.md)

### `multi`

```
#include "curl_memory.h"
#include "multiif.h"
#include "rand.h"
```

[↑ Back to docs](mqtt_c_docs.md)

### `multiif`

```
#include "curl_memory.h"
#include "multiif.h"
#include "rand.h"
```

[↑ Back to docs](mqtt_c_docs.md)


## N

### `NOT`

```

  "NOT A STATE"
};
```

[↑ Back to docs](mqtt_c_docs.md)

### `NULL`

```
  mqtt_done,                          /* done */
  ZERO_NULL,                          /* do_more */
  ZERO_NULL,                          /* connect_...
```

[↑ Back to docs](mqtt_c_docs.md)

### `name`

```
/* add user to the CONNECT packet */
static int add_user(const char *username, const size_t ulen,
                    unsigned char *pkt, const size_t...
```

[↑ Back to docs](mqtt_c_docs.md)

### `nbytes`

```

static CURLcode mqtt_recv_atleast(struct Curl_easy *data, size_t nbytes)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `need`

```
{
  /* magic number that need to be set properly */
  const size_t conn_flags_pos = remain_pos + 8;
```

[↑ Back to docs](mqtt_c_docs.md)

### `next`

```
                    enum mqttstate state,
                    enum mqttstate nextstate) /* used if state == FIRST */
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `nextstate`

```
                    enum mqttstate state,
                    enum mqttstate nextstate) /* used if state == FIRST */
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `not`

```
  default:
    failf(data, "State not handled yet");
    *done = TRUE;
```

[↑ Back to docs](mqtt_c_docs.md)

### `npacket`

```
    data->req.size = remlen;
    mq->npacket = remlen; /* get this many bytes */
    FALLTHROUGH();
```

[↑ Back to docs](mqtt_c_docs.md)

### `nread`

```
    unsigned char readbuf[1024];
    ssize_t nread;

```

[↑ Back to docs](mqtt_c_docs.md)

### `nsend`

```
  if(len != n) {
    size_t nsend = len - n;
    char *sendleftovers = Curl_memdup(&buf[n], nsend);
```

[↑ Back to docs](mqtt_c_docs.md)

### `number`

```
{
  /* magic number that need to be set properly */
  const size_t conn_flags_pos = remain_pos + 8;
```

[↑ Back to docs](mqtt_c_docs.md)


## O

### `occupy`

```

  /* getting how much occupy the remain length */
  remain_pos = mqtt_encode_len(remain, payloadlen + 10);
```

[↑ Back to docs](mqtt_c_docs.md)

### `one`

```

static CURLcode mqtt_do(struct Curl_easy *data, bool *done);
static CURLcode mqtt_done(struct Curl_easy *data,
```

[↑ Back to docs](mqtt_c_docs.md)

### `only`

```
{
  /* allocate the HTTP-specific struct for the Curl_easy, only to survive
     during this request */
```

[↑ Back to docs](mqtt_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_c_docs.md)

### `out`

```

/* Generic function called by the multi interface to figure out what socket(s)
   to wait for and for what actions during the DOING and PROTOCONNECT
```

[↑ Back to docs](mqtt_c_docs.md)

### `outgoing`

```
  if(mq->nsend) {
    /* send the remainder of an outgoing packet */
    char *ptr = mq->sendleftovers;
```

[↑ Back to docs](mqtt_c_docs.md)


## P

### `PORT_MQTT`

```
  ZERO_NULL,                          /* attach connection */
  PORT_MQTT,                          /* defport */
  CURLPROTO_MQTT,                   ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `PROTOCONNECT`

```
/* Generic function called by the multi interface to figure out what socket(s)
   to wait for and for what actions during the DOING and PROTOCONNECT
 ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `PROTOPT_NONE`

```
  CURLPROTO_MQTT,                     /* family */
  PROTOPT_NONE                        /* flags */
};
```

[↑ Back to docs](mqtt_c_docs.md)

### `PUBLISH`

```
#define MQTT_MSG_CONNACK   0x20
#define MQTT_MSG_PUBLISH   0x30
#define MQTT_MSG_SUBSCRIBE 0x82
```

[↑ Back to docs](mqtt_c_docs.md)

### `Password`

```
    if(rc) {
      failf(data, "Password is too large: [%zu]", plen);
      result = CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](mqtt_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `packet`

```

/* add the passwd to the CONNECT packet */
static int add_passwd(const char *passwd, const size_t plen,
```

[↑ Back to docs](mqtt_c_docs.md)

### `packetid`

```

  conn->proto.mqtt.packetid++;

```

[↑ Back to docs](mqtt_c_docs.md)

### `packetlen`

```
  char remain[4] = {0};
  size_t packetlen = 0;
  size_t payloadlen = 0;
```

[↑ Back to docs](mqtt_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_c_docs.md)

### `passwd`

```

/* add the passwd to the CONNECT packet */
static int add_passwd(const char *passwd, const size_t plen,
```

[↑ Back to docs](mqtt_c_docs.md)

### `password`

```

  /* set password flag */
  pkt[conn_flags_pos] |= 0x40;
```

[↑ Back to docs](mqtt_c_docs.md)

### `path`

```
{
  char *path = data->state.up.path;
  CURLcode result = CURLE_URL_MALFORMAT;
```

[↑ Back to docs](mqtt_c_docs.md)

### `payload`

```
  size_t packetlen = 0;
  size_t payloadlen = 0;
  size_t start_user = 0;
```

[↑ Back to docs](mqtt_c_docs.md)

### `payloadlen`

```
  size_t packetlen = 0;
  size_t payloadlen = 0;
  size_t start_user = 0;
```

[↑ Back to docs](mqtt_c_docs.md)

### `perform_getsock`

```
  ZERO_NULL,                          /* domore_getsock */
  ZERO_NULL,                          /* perform_getsock */
  ZERO_NULL,                   ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mqtt_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mqtt_c_docs.md)

### `pkt`

```
static int add_passwd(const char *passwd, const size_t plen,
                       char *pkt, const size_t start, int remain_pos)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `pkt_hd`

```
      Curl_debug(data, CURLINFO_HEADER_IN, (char *)&recvbyte, 1);
      mq->pkt_hd[mq->npacket++] = recvbyte;
    } while((recvbyte & 0x80) && (mq->np...
```

[↑ Back to docs](mqtt_c_docs.md)

### `plen`

```
/* add the passwd to the CONNECT packet */
static int add_passwd(const char *passwd, const size_t plen,
                       char *pkt, const size_t...
```

[↑ Back to docs](mqtt_c_docs.md)

### `plus`

```
  payloadlen = ulen + plen + MQTT_CLIENTID_LEN + 2;
  /* The plus 2 are for the MSB and LSB describing the length of the string to
   * be added on th...
```

[↑ Back to docs](mqtt_c_docs.md)

### `pos`

```
static int add_passwd(const char *passwd, const size_t plen,
                       char *pkt, const size_t start, int remain_pos)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `position`

```

  /* position where starts the user payload */
  start_user = pos + 3 + MQTT_CLIENTID_LEN;
```

[↑ Back to docs](mqtt_c_docs.md)

### `postfields`

```
  CURLcode result;
  char *payload = data->set.postfields;
  size_t payloadlen;
```

[↑ Back to docs](mqtt_c_docs.md)

### `postfieldsize`

```
  char encodedbytes[4];
  curl_off_t postfieldsize = data->set.postfieldsize;

```

[↑ Back to docs](mqtt_c_docs.md)

### `premature`

```
static CURLcode mqtt_done(struct Curl_easy *data,
                          CURLcode status, bool premature);
static CURLcode mqtt_doing(struct Curl_e...
```

[↑ Back to docs](mqtt_c_docs.md)

### `progress`

```
#include "sendf.h"
#include "progress.h"
#include "mqtt.h"
```

[↑ Back to docs](mqtt_c_docs.md)

### `properly`

```
{
  /* magic number that need to be set properly */
  const size_t conn_flags_pos = remain_pos + 8;
```

[↑ Back to docs](mqtt_c_docs.md)

### `proto`

```
/*
 * MQTT protocol handler.
 */
```

[↑ Back to docs](mqtt_c_docs.md)

### `proto_getsock`

```
  mqtt_doing,                         /* doing */
  ZERO_NULL,                          /* proto_getsock */
  mqtt_getsock,                       /* d...
```

[↑ Back to docs](mqtt_c_docs.md)

### `protocol`

```
/*
 * MQTT protocol handler.
 */
```

[↑ Back to docs](mqtt_c_docs.md)

### `provided`

```

  /* length of password provided */
  pkt[start] = (char)((plen >> 8) & 0xFF);
```

[↑ Back to docs](mqtt_c_docs.md)

### `ptr`

```
  /* extracting username from request */
  const char *username = data->state.aptr.user ?
    data->state.aptr.user : "";
```

[↑ Back to docs](mqtt_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_c_docs.md)


## Q

### `QoS`

```
  packetlen = topiclen + 5; /* packetid + topic (has a two byte length field)
                               + 2 bytes topic length + QoS byte */
  n ...
```

[↑ Back to docs](mqtt_c_docs.md)


## R

### `REJECT_NADA`

```
  if(strlen(path) > 1) {
    result = Curl_urldecode(path + 1, 0, topic, topiclen, REJECT_NADA);
    if(!result && (*topiclen > 0xffff)) {
```

[↑ Back to docs](mqtt_c_docs.md)

### `Read`

```
  case MQTT_FIRST:
    /* Read the initial byte only */
    result = Curl_xfer_recv(data, (char *)&mq->firstbyte, 1, &nread);
```

[↑ Back to docs](mqtt_c_docs.md)

### `Refer`

```
  /* The plus 2 are for the MSB and LSB describing the length of the string to
   * be added on the payload. Refer to spec 1.5.2 and 1.5.4 */
  if(ule...
```

[↑ Back to docs](mqtt_c_docs.md)

### `Remaining`

```
    remlen = mq->remaining_length;
    infof(data, "Remaining length: %zu bytes", remlen);
    if(data->set.max_filesize &&
```

[↑ Back to docs](mqtt_c_docs.md)

### `rand`

```
#include "multiif.h"
#include "rand.h"

```

[↑ Back to docs](mqtt_c_docs.md)

### `read`

```
  if(rlen < nbytes) {
    unsigned char readbuf[1024];
    ssize_t nread;
```

[↑ Back to docs](mqtt_c_docs.md)

### `readbuf`

```
  if(rlen < nbytes) {
    unsigned char readbuf[1024];
    ssize_t nread;
```

[↑ Back to docs](mqtt_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_c_docs.md)

### `recvbuf`

```
    return CURLE_OUT_OF_MEMORY;
  Curl_dyn_init(&mq->recvbuf, DYN_MQTT_RECV);
  data->req.p.mqtt = mq;
```

[↑ Back to docs](mqtt_c_docs.md)

### `recvbyte`

```
  ssize_t nread;
  unsigned char recvbyte;

```

[↑ Back to docs](mqtt_c_docs.md)

### `remain`

```
static int add_passwd(const char *passwd, const size_t plen,
                       char *pkt, const size_t start, int remain_pos)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `remain_pos`

```
static int add_passwd(const char *passwd, const size_t plen,
                       char *pkt, const size_t start, int remain_pos)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `remainder`

```
  if(mq->nsend) {
    /* send the remainder of an outgoing packet */
    char *ptr = mq->sendleftovers;
```

[↑ Back to docs](mqtt_c_docs.md)

### `remaining`

```
  packet[0] = MQTT_MSG_CONNECT;
  /* remaining length field */
  memcpy(&packet[1], remain, remain_pos);
```

[↑ Back to docs](mqtt_c_docs.md)

### `remaining_length`

```
    /* -- switched state -- */
    remlen = mq->remaining_length;
    infof(data, "Remaining length: %zu bytes", remlen);
```

[↑ Back to docs](mqtt_c_docs.md)

### `remaininglength`

```
  size_t i = 0;
  size_t remaininglength;
  size_t encodelen;
```

[↑ Back to docs](mqtt_c_docs.md)

### `remember`

```
    Curl_debug(data, CURLINFO_HEADER_IN, (char *)&mq->firstbyte, 1);
    /* remember the first byte */
    mq->npacket = 0;
```

[↑ Back to docs](mqtt_c_docs.md)

### `remlen`

```
  ssize_t nread;
  size_t remlen;
  struct mqtt_conn *mqtt = &conn->proto.mqtt;
```

[↑ Back to docs](mqtt_c_docs.md)

### `req`

```
  /* allocate the HTTP-specific struct for the Curl_easy, only to survive
     during this request */
  struct MQTT *mq;
```

[↑ Back to docs](mqtt_c_docs.md)

### `request`

```
  /* allocate the HTTP-specific struct for the Curl_easy, only to survive
     during this request */
  struct MQTT *mq;
```

[↑ Back to docs](mqtt_c_docs.md)

### `rest`

```
  case MQTT_PUB_REMAIN: {
    /* read rest of packet, but no more. Cap to buffer size */
    char buffer[4*1024];
```

[↑ Back to docs](mqtt_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_OK;
  struct MQTT *mq = data->req.p.mqtt;
```

[↑ Back to docs](mqtt_c_docs.md)

### `return`

```
  if(!mq)
    return CURLE_OUT_OF_MEMORY;
  Curl_dyn_init(&mq->recvbuf, DYN_MQTT_RECV);
```

[↑ Back to docs](mqtt_c_docs.md)

### `rlen`

```
  char client_id[MQTT_CLIENTID_LEN + 1] = "curl";
  const size_t clen = strlen("curl");
  char *packet = NULL;
```

[↑ Back to docs](mqtt_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mqtt_c_docs.md)

### `STATE`

```

  "NOT A STATE"
};
```

[↑ Back to docs](mqtt_c_docs.md)

### `SUBACK`

```
#define MQTT_MSG_SUBSCRIBE 0x82
#define MQTT_MSG_SUBACK    0x90
#define MQTT_MSG_DISCONNECT 0xe0
```

[↑ Back to docs](mqtt_c_docs.md)

### `Set`

```

/* Set initial values of CONNECT packet */
static int init_connpack(char *packet, char *remain, int remain_pos)
```

[↑ Back to docs](mqtt_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mqtt_c_docs.md)

### `State`

```
  default:
    failf(data, "State not handled yet");
    *done = TRUE;
```

[↑ Back to docs](mqtt_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Björn Stenberg, <bjorn@haxx.se>
```

[↑ Back to docs](mqtt_c_docs.md)

### `scheme`

```
const struct Curl_handler Curl_handler_mqtt = {
  "mqtt",                             /* scheme */
  mqtt_setup_conn,                    /* setup_conn...
```

[↑ Back to docs](mqtt_c_docs.md)

### `select`

```
#include "mqtt.h"
#include "select.h"
#include "strdup.h"
```

[↑ Back to docs](mqtt_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_c_docs.md)

### `send`

```
#include "transfer.h"
#include "sendf.h"
#include "progress.h"
```

[↑ Back to docs](mqtt_c_docs.md)

### `sendf`

```
#include "transfer.h"
#include "sendf.h"
#include "progress.h"
```

[↑ Back to docs](mqtt_c_docs.md)

### `sending`

```
  if(result) {
    failf(data, "Error %d sending MQTT CONNECT request", result);
    return result;
```

[↑ Back to docs](mqtt_c_docs.md)

### `sendleftovers`

```
    size_t nsend = len - n;
    char *sendleftovers = Curl_memdup(&buf[n], nsend);
    if(!sendleftovers)
```

[↑ Back to docs](mqtt_c_docs.md)

### `server`

```
    if(!nread) {
      infof(data, "server disconnected");
      result = CURLE_PARTIAL_FILE;
```

[↑ Back to docs](mqtt_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](mqtt_c_docs.md)

### `setup_connection`

```
  "mqtt",                             /* scheme */
  mqtt_setup_conn,                    /* setup_connection */
  mqtt_do,                            ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_c_docs.md)

### `size`

```

  mq = calloc(1, sizeof(struct MQTT));
  if(!mq)
```

[↑ Back to docs](mqtt_c_docs.md)

### `size_t`

```
static CURLcode mqtt_send(struct Curl_easy *data,
                          char *buf, size_t len)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `sizeof`

```

  mq = calloc(1, sizeof(struct MQTT));
  if(!mq)
```

[↑ Back to docs](mqtt_c_docs.md)

### `sock`

```
static CURLcode mqtt_doing(struct Curl_easy *data, bool *done);
static int mqtt_getsock(struct Curl_easy *data, struct connectdata *conn,
            ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `socket`

```
static int mqtt_getsock(struct Curl_easy *data, struct connectdata *conn,
                        curl_socket_t *sock);
static CURLcode mqtt_setup_con...
```

[↑ Back to docs](mqtt_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_c_docs.md)

### `spec`

```
{
  /* allocate the HTTP-specific struct for the Curl_easy, only to survive
     during this request */
```

[↑ Back to docs](mqtt_c_docs.md)

### `specific`

```
{
  /* allocate the HTTP-specific struct for the Curl_easy, only to survive
     during this request */
```

[↑ Back to docs](mqtt_c_docs.md)

### `ssize_t`

```
    unsigned char readbuf[1024];
    ssize_t nread;

```

[↑ Back to docs](mqtt_c_docs.md)

### `start`

```
static int add_passwd(const char *passwd, const size_t plen,
                       char *pkt, const size_t start, int remain_pos)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `start_pwd`

```
  size_t start_user = 0;
  size_t start_pwd = 0;
  char client_id[MQTT_CLIENTID_LEN + 1] = "curl";
```

[↑ Back to docs](mqtt_c_docs.md)

### `start_user`

```
  size_t payloadlen = 0;
  size_t start_user = 0;
  size_t start_pwd = 0;
```

[↑ Back to docs](mqtt_c_docs.md)

### `starts`

```
{
  /* Fixed header starts */
  /* packet type */
```

[↑ Back to docs](mqtt_c_docs.md)

### `state`

```
   to wait for and for what actions during the DOING and PROTOCONNECT
   states */
static int mqtt_getsock(struct Curl_easy *data,
```

[↑ Back to docs](mqtt_c_docs.md)

### `statenames`

```
#ifdef DEBUGBUILD
static const char *statenames[]={
  "MQTT_FIRST",
```

[↑ Back to docs](mqtt_c_docs.md)

### `states`

```
   to wait for and for what actions during the DOING and PROTOCONNECT
   states */
static int mqtt_getsock(struct Curl_easy *data,
```

[↑ Back to docs](mqtt_c_docs.md)

### `static`

```

static CURLcode mqtt_do(struct Curl_easy *data, bool *done);
static CURLcode mqtt_done(struct Curl_easy *data,
```

[↑ Back to docs](mqtt_c_docs.md)

### `status`

```
static CURLcode mqtt_done(struct Curl_easy *data,
                          CURLcode status, bool premature);
static CURLcode mqtt_doing(struct Curl_e...
```

[↑ Back to docs](mqtt_c_docs.md)

### `strdup`

```
#include "select.h"
#include "strdup.h"
#include "url.h"
```

[↑ Back to docs](mqtt_c_docs.md)

### `string`

```
  payloadlen = ulen + plen + MQTT_CLIENTID_LEN + 2;
  /* The plus 2 are for the MSB and LSB describing the length of the string to
   * be added on th...
```

[↑ Back to docs](mqtt_c_docs.md)

### `strlen`

```
  char client_id[MQTT_CLIENTID_LEN + 1] = "curl";
  const size_t clen = strlen("curl");
  char *packet = NULL;
```

[↑ Back to docs](mqtt_c_docs.md)

### `struct`

```

static CURLcode mqtt_do(struct Curl_easy *data, bool *done);
static CURLcode mqtt_done(struct Curl_easy *data,
```

[↑ Back to docs](mqtt_c_docs.md)

### `subscribe`

```

static CURLcode mqtt_subscribe(struct Curl_easy *data)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `supports`

```
    if(!result && nread && (recvbyte & 0x80))
      /* MQTT supports up to 127 * 128^0 + 127 * 128^1 + 127 * 128^2 +
         127 * 128^3 bytes. serve...
```

[↑ Back to docs](mqtt_c_docs.md)

### `survive`

```
{
  /* allocate the HTTP-specific struct for the Curl_easy, only to survive
     during this request */
```

[↑ Back to docs](mqtt_c_docs.md)

### `switch`

```

  switch(mqtt->state) {
MQTT_SUBACK_COMING:
```

[↑ Back to docs](mqtt_c_docs.md)

### `switched`

```

    /* -- switched state -- */
    remlen = mq->remaining_length;
```

[↑ Back to docs](mqtt_c_docs.md)


## T

### `TRUE`

```
      infof(data, "Got DISCONNECT");
      *done = TRUE;
      goto end;
```

[↑ Back to docs](mqtt_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_c_docs.md)

### `Too`

```
    if(!result && (*topiclen > 0xffff)) {
      failf(data, "Too long MQTT topic");
      result = CURLE_URL_MALFORMAT;
```

[↑ Back to docs](mqtt_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_c_docs.md)

### `that`

```
{
  /* magic number that need to be set properly */
  const size_t conn_flags_pos = remain_pos + 8;
```

[↑ Back to docs](mqtt_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_c_docs.md)

### `to`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_c_docs.md)

### `too`

```
    if(rc) {
      failf(data, "Username is too large: [%zu]", ulen);
      result = CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](mqtt_c_docs.md)

### `topic`

```

static CURLcode mqtt_get_topic(struct Curl_easy *data,
                               char **topic, size_t *topiclen)
```

[↑ Back to docs](mqtt_c_docs.md)

### `topiclen`

```
static CURLcode mqtt_get_topic(struct Curl_easy *data,
                               char **topic, size_t *topiclen)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `transfer`

```
#include <curl/curl.h>
#include "transfer.h"
#include "sendf.h"
```

[↑ Back to docs](mqtt_c_docs.md)

### `tried`

```
      /* MQTT supports up to 127 * 128^0 + 127 * 128^1 + 127 * 128^2 +
         127 * 128^3 bytes. server tried to send more */
      result = CURLE_W...
```

[↑ Back to docs](mqtt_c_docs.md)

### `two`

```

  packetlen = topiclen + 5; /* packetid + topic (has a two byte length field)
                               + 2 bytes topic length + QoS byte */
```

[↑ Back to docs](mqtt_c_docs.md)

### `type`

```
  /* Fixed header starts */
  /* packet type */
  packet[0] = MQTT_MSG_CONNECT;
```

[↑ Back to docs](mqtt_c_docs.md)


## U

### `URL`

```

#ifndef CURL_DISABLE_MQTT

```

[↑ Back to docs](mqtt_c_docs.md)

### `Username`

```
    if(rc) {
      failf(data, "Username is too large: [%zu]", ulen);
      result = CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](mqtt_c_docs.md)

### `Using`

```
  }
  infof(data, "Using client id '%s'", client_id);

```

[↑ Back to docs](mqtt_c_docs.md)

### `ulen`

```
/* add user to the CONNECT packet */
static int add_user(const char *username, const size_t ulen,
                    unsigned char *pkt, const size_t...
```

[↑ Back to docs](mqtt_c_docs.md)

### `unconditionally`

```
  CURLcode result = CURLE_OK;
  *done = FALSE; /* unconditionally */

```

[↑ Back to docs](mqtt_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](mqtt_c_docs.md)

### `unsigned`

```
  for(i = 0; (len > 0) && (i<4); i++) {
    unsigned char encoded;
    encoded = len % 0x80;
```

[↑ Back to docs](mqtt_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](mqtt_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_c_docs.md)

### `used`

```
                    enum mqttstate state,
                    enum mqttstate nextstate) /* used if state == FIRST */
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `user`

```

/* add user to the CONNECT packet */
static int add_user(const char *username, const size_t ulen,
```

[↑ Back to docs](mqtt_c_docs.md)

### `username`

```
/* add user to the CONNECT packet */
static int add_user(const char *username, const size_t ulen,
                    unsigned char *pkt, const size_t...
```

[↑ Back to docs](mqtt_c_docs.md)


## V

### `Variable`

```

  /* Variable header starts */
  /* protocol length */
```

[↑ Back to docs](mqtt_c_docs.md)

### `values`

```

/* Set initial values of CONNECT packet */
static int init_connpack(char *packet, char *remain, int remain_pos)
```

[↑ Back to docs](mqtt_c_docs.md)

### `variable`

```
  packet[remain_pos + 10] = 0x3c;
  /* end of variable header */
  return remain_pos + 10;
```

[↑ Back to docs](mqtt_c_docs.md)

### `verify`

```

static CURLcode mqtt_verify_connack(struct Curl_easy *data)
{
```

[↑ Back to docs](mqtt_c_docs.md)

### `void`

```
  struct MQTT *mq;
  (void)conn;
  DEBUGASSERT(data->req.p.mqtt == NULL);
```

[↑ Back to docs](mqtt_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mqtt_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mqtt_c_docs.md)

### `wait`

```
/* Generic function called by the multi interface to figure out what socket(s)
   to wait for and for what actions during the DOING and PROTOCONNECT
 ...
```

[↑ Back to docs](mqtt_c_docs.md)

### `warnless`

```
#include "escape.h"
#include "warnless.h"
#include "curl_printf.h"
```

[↑ Back to docs](mqtt_c_docs.md)

### `was`

```
  start_pwd = start_user + ulen;
  /* if username was provided, add it to the packet */
  if(ulen) {
```

[↑ Back to docs](mqtt_c_docs.md)

### `way`

```

/* The only way to change state */
static void mqstate(struct Curl_easy *data,
```

[↑ Back to docs](mqtt_c_docs.md)

### `what`

```

/* Generic function called by the multi interface to figure out what socket(s)
   to wait for and for what actions during the DOING and PROTOCONNECT
```

[↑ Back to docs](mqtt_c_docs.md)

### `when`

```
/*
 * Called when the first byte was already read.
 */
```

[↑ Back to docs](mqtt_c_docs.md)

### `where`

```

  /* position where starts the user payload */
  start_user = pos + 3 + MQTT_CLIENTID_LEN;
```

[↑ Back to docs](mqtt_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_c_docs.md)

### `while`

```
      mq->pkt_hd[mq->npacket++] = recvbyte;
    } while((recvbyte & 0x80) && (mq->npacket < 4));
    if(!result && nread && (recvbyte & 0x80))
```

[↑ Back to docs](mqtt_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mqtt_c_docs.md)

### `without`

```
  if(!payload) {
    DEBUGF(infof(data, "mqtt_publish without payload, return bad arg"));
    return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](mqtt_c_docs.md)

### `write_resp`

```
  ZERO_NULL,                          /* disconnect */
  ZERO_NULL,                          /* write_resp */
  ZERO_NULL,                          /*...
```

[↑ Back to docs](mqtt_c_docs.md)

### `write_resp_hd`

```
  ZERO_NULL,                          /* write_resp */
  ZERO_NULL,                          /* write_resp_hd */
  ZERO_NULL,                         ...
```

[↑ Back to docs](mqtt_c_docs.md)


## X

### `x00`

```
    return 1;
  pkt[start] = 0x00;
  pkt[start + 1] = MQTT_CLIENTID_LEN;
```

[↑ Back to docs](mqtt_c_docs.md)

### `xe0`

```
#define MQTT_MSG_SUBACK    0x90
#define MQTT_MSG_DISCONNECT 0xe0

```

[↑ Back to docs](mqtt_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_c_docs.md)

### `yet`

```
  default:
    failf(data, "State not handled yet");
    *done = TRUE;
```

[↑ Back to docs](mqtt_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_c_docs.md)


## Z

### `ZERO_NULL`

```
  mqtt_done,                          /* done */
  ZERO_NULL,                          /* do_more */
  ZERO_NULL,                          /* connect_...
```

[↑ Back to docs](mqtt_c_docs.md)

### `zero`

```
  memcpy(&packet[5 + n], topic, topiclen);
  packet[5 + n + topiclen] = 0; /* QoS zero */

```

[↑ Back to docs](mqtt_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
