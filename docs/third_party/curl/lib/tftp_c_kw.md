# Keywords Index: tftp.c

**Source:** `third_party/curl/lib/tftp.c`
**Total Keywords:** 500

---


## A

### `ACK`

```
  TFTP_EVENT_DATA = 3,
  TFTP_EVENT_ACK = 4,
  TFTP_EVENT_ERROR = 5,
```

[↑ Back to docs](tftp_c_docs.md)

### `AIX`

```
     * for bind() to better work with IPv6 or whatever size the struct could
     * have, but we learned that at least Tru64, AIX and IRIX *requires* ...
```

[↑ Back to docs](tftp_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tftp_c_docs.md)

### `ASCII`

```
typedef enum {
  TFTP_MODE_NETASCII = 0,
  TFTP_MODE_OCTET
```

[↑ Back to docs](tftp_c_docs.md)

### `Ack`

```
    if(event == TFTP_EVENT_ACK) {
      /* Ack the packet */
      int rblock = getrpacketblock(&state->rpacket);
```

[↑ Back to docs](tftp_c_docs.md)

### `Average`

```

  /* Average reposting an ACK after 5 seconds */
  state->retry_max = (int)timeout/5;
```

[↑ Back to docs](tftp_c_docs.md)

### `about`

```

      /* tsize should be ignored on upload: Who cares about the size of the
         remote file? */
```

[↑ Back to docs](tftp_c_docs.md)

### `accept`

```
          * 65535 when the block number wraps to 0. So when we are expecting
          * 0, also accept 65535. See
          * https://www.syslinux.or...
```

[↑ Back to docs](tftp_c_docs.md)

### `ack`

```

struct tftp_packet {
  unsigned char *data;
```

[↑ Back to docs](tftp_c_docs.md)

### `acknowledgement`

```
  case TFTP_EVENT_OACK:
    /* ACK option acknowledgement so we can move on to data */
    state->block = 0;
```

[↑ Back to docs](tftp_c_docs.md)

### `actually`

```
    }
    /* As RFC3617 describes the separator slash is not actually part of the
       filename so we skip the always-present first letter of the pa...
```

[↑ Back to docs](tftp_c_docs.md)

### `add`

```
#include "strerror.h"
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
#include "multiif.h"
```

[↑ Back to docs](tftp_c_docs.md)

### `addition`

```

    /* optional addition of TFTP options */
    if(!data->set.tftp_no_options) {
```

[↑ Back to docs](tftp_c_docs.md)

### `additional`

```
    /* TFTP considers data block size < 512 bytes as an end of session. So
     * in some cases we must wait for additional data to build full (512 by...
```

[↑ Back to docs](tftp_c_docs.md)

### `address`

```
     *
     * Therefore we use the size from the address we connected to, which we
     * assume uses the same IP version and thus hopefully this work...
```

[↑ Back to docs](tftp_c_docs.md)

### `addrlen`

```
  struct Curl_sockaddr_storage   remote_addr;
  curl_socklen_t  remote_addrlen;
  int             rbytes;
```

[↑ Back to docs](tftp_c_docs.md)

### `after`

```

  /* Average reposting an ACK after 5 seconds */
  state->retry_max = (int)timeout/5;
```

[↑ Back to docs](tftp_c_docs.md)

### `again`

```
    else if(state->block == rblock) {
      /* This is the last recently received block again. Log it and ACK it
         again. */
```

[↑ Back to docs](tftp_c_docs.md)

### `all`

```

/* RFC2348 allows the block size to be negotiated */
#define TFTP_BLKSIZE_DEFAULT 512
```

[↑ Back to docs](tftp_c_docs.md)

### `alloc`

```
      else if(blksize > state->requested_blksize) {
        /* could realloc pkt buffers here, but the spec does not call out
         * support for t...
```

[↑ Back to docs](tftp_c_docs.md)

### `allocated`

```
        failf(data, "%s (%ld)",
              "server requested blksize larger than allocated", blksize);
        return CURLE_TFTP_ILLEGAL;
```

[↑ Back to docs](tftp_c_docs.md)

### `allows`

```

/* RFC2348 allows the block size to be negotiated */
#define TFTP_BLKSIZE_DEFAULT 512
```

[↑ Back to docs](tftp_c_docs.md)

### `already`

```
  if(!conn->bits.bound) {
    /* If not already bound, bind to any interface, random UDP port. If it is
     * reused or a custom local port was desir...
```

[↑ Back to docs](tftp_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `always`

```
    /* As RFC3617 describes the separator slash is not actually part of the
       filename so we skip the always-present first letter of the path
   ...
```

[↑ Back to docs](tftp_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tftp_c_docs.md)

### `any`

```
  if(!conn->bits.bound) {
    /* If not already bound, bind to any interface, random UDP port. If it is
     * reused or a custom local port was desir...
```

[↑ Back to docs](tftp_c_docs.md)

### `archives`

```
          * 0, also accept 65535. See
          * https://www.syslinux.org/archives/2010-September/015612.html
          * */
```

[↑ Back to docs](tftp_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tftp_c_docs.md)

### `argument`

```

    /* the typecase for the 3rd argument is mostly for systems that do
       not have a size_t argument, like older unixes that want an 'int' */
```

[↑ Back to docs](tftp_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](tftp_c_docs.md)

### `as`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tftp_c_docs.md)

### `ascii`

```

  /* Set ascii mode if -B flag was used */
  if(data->state.prefer_ascii)
```

[↑ Back to docs](tftp_c_docs.md)

### `assume`

```
     * Therefore we use the size from the address we connected to, which we
     * assume uses the same IP version and thus hopefully this works for b...
```

[↑ Back to docs](tftp_c_docs.md)

### `attach`

```
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,                            /* attach connection */
  PORT_TFTP,           ...
```

[↑ Back to docs](tftp_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tftp_c_docs.md)


## B

### `Bail`

```
        state->retries++;
        /* Bail out if over the maximum */
        if(state->retries>state->retry_max) {
```

[↑ Back to docs](tftp_c_docs.md)

### `But`

```

  /* But bound the total number */
  if(state->retry_max<3)
```

[↑ Back to docs](tftp_c_docs.md)

### `Bytes`

```
  struct SingleRequest *k = &data->req;
  size_t cb; /* Bytes currently read */
  char buffer[STRERROR_LEN];
```

[↑ Back to docs](tftp_c_docs.md)

### `bail`

```
  if(timeout_ms < 0) {
    /* time-out, bail out, go home */
    failf(state->data, "Connection time-out");
```

[↑ Back to docs](tftp_c_docs.md)

### `based`

```
 *
 * Set timeouts based on state machine state.
 * Use user provided connect timeouts until DATA or ACK
```

[↑ Back to docs](tftp_c_docs.md)

### `basically`

```

  /* we do not keep TFTP connections up basically because there is none or very
   * little gain for UDP */
```

[↑ Back to docs](tftp_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tftp_c_docs.md)

### `because`

```

  /* we do not keep TFTP connections up basically because there is none or very
   * little gain for UDP */
```

[↑ Back to docs](tftp_c_docs.md)

### `been`

```
    /* If not already bound, bind to any interface, random UDP port. If it is
     * reused or a custom local port was desired, this has already been ...
```

[↑ Back to docs](tftp_c_docs.md)

### `best`

```
    failf(data, "Received too short packet");
    /* Not a timeout, but how best to handle it? */
    state->event = TFTP_EVENT_TIMEOUT;
```

[↑ Back to docs](tftp_c_docs.md)

### `better`

```
     * We once used the size of the local_addr struct as the third argument
     * for bind() to better work with IPv6 or whatever size the struct cou...
```

[↑ Back to docs](tftp_c_docs.md)

### `bigger`

```
        /* could realloc pkt buffers here, but the spec does not call out
         * support for the server requesting a bigger blksize than the clien...
```

[↑ Back to docs](tftp_c_docs.md)

### `binary`

```
    case 'O': /* octet mode */
    case 'I': /* binary mode */
    default:
```

[↑ Back to docs](tftp_c_docs.md)

### `bind`

```
  if(!conn->bits.bound) {
    /* If not already bound, bind to any interface, random UDP port. If it is
     * reused or a custom local port was desir...
```

[↑ Back to docs](tftp_c_docs.md)

### `bits`

```

  if(!conn->bits.bound) {
    /* If not already bound, bind to any interface, random UDP port. If it is
```

[↑ Back to docs](tftp_c_docs.md)

### `blksize`

```
#define TFTP_BLKSIZE_DEFAULT 512
#define TFTP_OPTION_BLKSIZE "blksize"

```

[↑ Back to docs](tftp_c_docs.md)

### `block`

```

/* RFC2348 allows the block size to be negotiated */
#define TFTP_BLKSIZE_DEFAULT 512
```

[↑ Back to docs](tftp_c_docs.md)

### `blocknum`

```

/* the next blocknum is x + 1 but it needs to wrap at an unsigned 16bit
   boundary */
```

[↑ Back to docs](tftp_c_docs.md)

### `blocksize`

```
      if(!blksize) {
        failf(data, "invalid blocksize value in OACK packet");
        return CURLE_TFTP_ILLEGAL;
```

[↑ Back to docs](tftp_c_docs.md)

### `bool`

```
static CURLcode tftp_tx(struct tftp_state_data *state, tftp_event_t event);
static CURLcode tftp_connect(struct Curl_easy *data, bool *done);
static C...
```

[↑ Back to docs](tftp_c_docs.md)

### `both`

```
                 state->remote_addrlen);
    /* do not bother with the return code, but if the socket is still up we
     * should be a good TFTP clie...
```

[↑ Back to docs](tftp_c_docs.md)

### `bother`

```
                 state->remote_addrlen);
    /* do not bother with the return code, but if the socket is still up we
     * should be a good TFTP clie...
```

[↑ Back to docs](tftp_c_docs.md)

### `bound`

```

  /* But bound the total number */
  if(state->retry_max<3)
```

[↑ Back to docs](tftp_c_docs.md)

### `boundary`

```
/* the next blocknum is x + 1 but it needs to wrap at an unsigned 16bit
   boundary */
#define NEXT_BLOCKNUM(x) (((x) + 1)&0xffff)
```

[↑ Back to docs](tftp_c_docs.md)

### `break`

```
    free(filename);
    break;

```

[↑ Back to docs](tftp_c_docs.md)

### `buf`

```

static const char *tftp_option_get(const char *buf, size_t len,
                                   const char **option, const char **value)
```

[↑ Back to docs](tftp_c_docs.md)

### `buffer`

```
      else if(blksize > state->requested_blksize) {
        /* could realloc pkt buffers here, but the spec does not call out
         * support for t...
```

[↑ Back to docs](tftp_c_docs.md)

### `buffers`

```
      else if(blksize > state->requested_blksize) {
        /* could realloc pkt buffers here, but the spec does not call out
         * support for t...
```

[↑ Back to docs](tftp_c_docs.md)

### `bufptr`

```
  char buffer[STRERROR_LEN];
  char *bufptr;
  bool eos;
```

[↑ Back to docs](tftp_c_docs.md)

### `bug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](tftp_c_docs.md)

### `build`

```
    /* TFTP considers data block size < 512 bytes as an end of session. So
     * in some cases we must wait for additional data to build full (512 by...
```

[↑ Back to docs](tftp_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tftp_c_docs.md)

### `byte`

```
  curl_socklen_t  remote_addrlen;
  int             rbytes;
  int             sbytes;
```

[↑ Back to docs](tftp_c_docs.md)

### `bytes`

```
  curl_socklen_t  remote_addrlen;
  int             rbytes;
  int             sbytes;
```

[↑ Back to docs](tftp_c_docs.md)


## C

### `CLIENTWRITE_BODY`

```
         (NEXT_BLOCKNUM(state->block) == getrpacketblock(&state->rpacket))) {
        result = Curl_client_write(data, CLIENTWRITE_BODY,
             ...
```

[↑ Back to docs](tftp_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tftp_c_docs.md)

### `CURL`

```

#ifndef CURL_DISABLE_TFTP

```

[↑ Back to docs](tftp_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
    default:
      result = CURLE_ABORTED_BY_CALLBACK;
      break;
```

[↑ Back to docs](tftp_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
    case TFTP_ERR_NORESPONSE:
      result = CURLE_COULDNT_CONNECT;
      break;
```

[↑ Back to docs](tftp_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](tftp_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
    failf(state->data, "Connection time-out");
    return CURLE_OPERATION_TIMEDOUT;
  }
```

[↑ Back to docs](tftp_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!state)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](tftp_c_docs.md)

### `CURLE_REMOTE_DISK_FULL`

```
    case TFTP_ERR_DISKFULL:
      result = CURLE_REMOTE_DISK_FULL;
      break;
```

[↑ Back to docs](tftp_c_docs.md)

### `CURLE_REMOTE_FILE_EXISTS`

```
    case TFTP_ERR_EXISTS:
      result = CURLE_REMOTE_FILE_EXISTS;
      break;
```

[↑ Back to docs](tftp_c_docs.md)

### `CURLE_SEND_ERROR`

```
      failf(data, "%s", Curl_strerror(SOCKERRNO, buffer, sizeof(buffer)));
      return CURLE_SEND_ERROR;
    }
```

[↑ Back to docs](tftp_c_docs.md)

### `CURLE_TFTP_ILLEGAL`

```
      failf(data, "Malformed ACK packet, rejecting");
      return CURLE_TFTP_ILLEGAL;
    }
```

[↑ Back to docs](tftp_c_docs.md)

### `CURLE_TFTP_NOSUCHUSER`

```
    case TFTP_ERR_NOSUCHUSER:
      result = CURLE_TFTP_NOSUCHUSER;
      break;
```

[↑ Back to docs](tftp_c_docs.md)

### `CURLE_TFTP_NOTFOUND`

```
    case TFTP_ERR_NOTFOUND:
      result = CURLE_TFTP_NOTFOUND;
      break;
```

[↑ Back to docs](tftp_c_docs.md)

### `CURLE_TFTP_PERM`

```
    case TFTP_ERR_PERM:
      result = CURLE_TFTP_PERM;
      break;
```

[↑ Back to docs](tftp_c_docs.md)

### `CURLE_TFTP_UNKNOWNID`

```
    case TFTP_ERR_UNKNOWNID:
      result = CURLE_TFTP_UNKNOWNID;
      break;
```

[↑ Back to docs](tftp_c_docs.md)

### `CURLPROTO_TFTP`

```
  PORT_TFTP,                            /* defport */
  CURLPROTO_TFTP,                       /* protocol */
  CURLPROTO_TFTP,                       /...
```

[↑ Back to docs](tftp_c_docs.md)

### `CURL_DISABLE_TFTP`

```

#ifndef CURL_DISABLE_TFTP

```

[↑ Back to docs](tftp_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
  CURLcode result;
#ifndef CURL_DISABLE_VERBOSE_STRINGS
  struct Curl_easy *data = state->data;
```

[↑ Back to docs](tftp_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
  infof(state->data,
        "set timeouts for state %d; Total % " CURL_FORMAT_CURL_OFF_T
        ", retry %d maxtry %d",
```

[↑ Back to docs](tftp_c_docs.md)

### `CURL_SA_FAMILY_T`

```
  ((struct sockaddr *)&state->local_addr)->sa_family =
    (CURL_SA_FAMILY_T)(conn->remote_addr->family);

```

[↑ Back to docs](tftp_c_docs.md)

### `CURLcode`

```
/* Forward declarations */
static CURLcode tftp_rx(struct tftp_state_data *state, tftp_event_t event);
static CURLcode tftp_tx(struct tftp_state_data ...
```

[↑ Back to docs](tftp_c_docs.md)

### `Called`

```
 *
 * Called once select fires and data is ready on the socket
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `Check`

```

    /* Check if completed (That is, a less than full packet is received) */
    if(state->rbytes < (ssize_t)state->blksize + 4) {
```

[↑ Back to docs](tftp_c_docs.md)

### `Compute`

```

  /* Compute drop-dead time */
  timeout_ms = Curl_timeleft(state->data, NULL, start);
```

[↑ Back to docs](tftp_c_docs.md)

### `Connected`

```

  infof(data, "%s", "Connected for transmit");
#endif
```

[↑ Back to docs](tftp_c_docs.md)

### `Connection`

```
    /* time-out, bail out, go home */
    failf(state->data, "Connection time-out");
    return CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](tftp_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_client_read`

```
    do {
      result = Curl_client_read(data, bufptr, state->blksize - state->sbytes,
                                &cb, &eos);
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_client_write`

```
         (NEXT_BLOCKNUM(state->block) == getrpacketblock(&state->rpacket))) {
        result = Curl_client_write(data, CLIENTWRITE_BODY,
             ...
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_easy`

```
  tftp_event_t    event;
  struct Curl_easy *data;
  curl_socket_t   sockfd;
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_tftp = {
  "tftp",                               /* scheme */
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_handler_tftp`

```

const struct Curl_handler Curl_handler_tftp = {
  "tftp",                               /* scheme */
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_now`

```
    else
      result = Curl_speedcheck(data, Curl_now());
  }
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_pgrsDone`

```

  if(Curl_pgrsDone(data))
    return CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_pgrsSetDownloadSize`

```
        }
        Curl_pgrsSetDownloadSize(data, tsize);
      }
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```
    k->writebytecount += state->sbytes;
    Curl_pgrsSetUploadCounter(data, k->writebytecount);
    break;
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_pgrsSetUploadSize`

```
      if(data->state.infilesize != -1)
        Curl_pgrsSetUploadSize(data, data->state.infilesize);
    }
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_pgrsStartNow`

```

  Curl_pgrsStartNow(data);

```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_pgrsUpdate`

```
    /* Update the progress meter */
    if(Curl_pgrsUpdate(data)) {
      tftp_state_machine(state, TFTP_EVENT_ERROR);
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_raw_toupper`

```
    *type = 0;                   /* it was in the middle of the hostname */
    command = Curl_raw_toupper(type[6]);

```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_safefree`

```
  if(state) {
    Curl_safefree(state->rpacket.data);
    Curl_safefree(state->spacket.data);
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_sockaddr_storage`

```
#include "strerror.h"
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
#include "multiif.h"
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_speedcheck`

```
    else
      result = Curl_speedcheck(data, Curl_now());
  }
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_strerror`

```
      char buffer[STRERROR_LEN];
      failf(data, "%s", Curl_strerror(SOCKERRNO, buffer, sizeof(buffer)));
    }
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_timeleft`

```
  /* Compute drop-dead time */
  timeout_ms = Curl_timeleft(state->data, NULL, start);

```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_urldecode`

```
       string. */
    result = Curl_urldecode(&state->data->state.up.path[1], 0,
                            &filename, NULL, REJECT_ZERO);
```

[↑ Back to docs](tftp_c_docs.md)

### `Curl_xfer_setup_nop`

```
      /* Tell curl we are done */
      Curl_xfer_setup_nop(data);
  }
```

[↑ Back to docs](tftp_c_docs.md)

### `calculating`

```
  else
    maxtime = 3600; /* use for calculating block timeouts */

```

[↑ Back to docs](tftp_c_docs.md)

### `call`

```
      else if(blksize > state->requested_blksize) {
        /* could realloc pkt buffers here, but the spec does not call out
         * support for t...
```

[↑ Back to docs](tftp_c_docs.md)

### `callback`

```
 *
 * The disconnect callback
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `calloc`

```

  state = conn->proto.tftpc = calloc(1, sizeof(struct tftp_state_data));
  if(!state)
```

[↑ Back to docs](tftp_c_docs.md)

### `can`

```
  case TFTP_EVENT_OACK:
    /* ACK option acknowledgement so we can move on to data */
    state->block = 0;
```

[↑ Back to docs](tftp_c_docs.md)

### `cares`

```

      /* tsize should be ignored on upload: Who cares about the size of the
         remote file? */
```

[↑ Back to docs](tftp_c_docs.md)

### `case`

```
#include "url.h"
#include "strcase.h"
#include "speedcheck.h"
```

[↑ Back to docs](tftp_c_docs.md)

### `cases`

```
    /* TFTP considers data block size < 512 bytes as an end of session. So
     * in some cases we must wait for additional data to build full (512 by...
```

[↑ Back to docs](tftp_c_docs.md)

### `causes`

```
      if(rblock != state->block &&
         /* There is a bug in tftpd-hpa that causes it to send us an ack for
          * 65535 when the block numbe...
```

[↑ Back to docs](tftp_c_docs.md)

### `char`

```
struct tftp_packet {
  unsigned char *data;
};
```

[↑ Back to docs](tftp_c_docs.md)

### `check`

```
#include "strcase.h"
#include "speedcheck.h"
#include "select.h"
```

[↑ Back to docs](tftp_c_docs.md)

### `checked`

```
  if(data->set.tftp_blksize)
    /* range checked when set */
    blksize = (int)data->set.tftp_blksize;
```

[↑ Back to docs](tftp_c_docs.md)

### `checkprefix`

```

    if(checkprefix(TFTP_OPTION_BLKSIZE, option)) {
      long blksize;
```

[↑ Back to docs](tftp_c_docs.md)

### `client`

```
        /* could realloc pkt buffers here, but the spec does not call out
         * support for the server requesting a bigger blksize than the clien...
```

[↑ Back to docs](tftp_c_docs.md)

### `code`

```
  TFTP_ERR_EXISTS,
  TFTP_ERR_NOSUCHUSER,  /* This will never be triggered by this code */

```

[↑ Back to docs](tftp_c_docs.md)

### `codes`

```

  /* The remaining error codes are internal to curl */
  TFTP_ERR_NONE = -100,
```

[↑ Back to docs](tftp_c_docs.md)

### `command`

```
  if(type) {
    char command;
    *type = 0;                   /* it was in the middle of the hostname */
```

[↑ Back to docs](tftp_c_docs.md)

### `complete`

```

    /* Check if completed (That is, a less than full packet is received) */
    if(state->rbytes < (ssize_t)state->blksize + 4) {
```

[↑ Back to docs](tftp_c_docs.md)

### `completed`

```

    /* Check if completed (That is, a less than full packet is received) */
    if(state->rbytes < (ssize_t)state->blksize + 4) {
```

[↑ Back to docs](tftp_c_docs.md)

### `conn`

```
#include "progress.h"
#include "connect.h"
#include "strerror.h"
```

[↑ Back to docs](tftp_c_docs.md)

### `connclose`

```
   * little gain for UDP */
  connclose(conn, "TFTP");

```

[↑ Back to docs](tftp_c_docs.md)

### `connect`

```
#include "progress.h"
#include "connect.h"
#include "strerror.h"
```

[↑ Back to docs](tftp_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                            /* do_more */
  tftp_connect,                         /* connect_it */
  tftp_multi_statemach,                ...
```

[↑ Back to docs](tftp_c_docs.md)

### `connectdata`

```
static CURLcode tftp_disconnect(struct Curl_easy *data,
                                struct connectdata *conn,
                                bool...
```

[↑ Back to docs](tftp_c_docs.md)

### `connected`

```
     *
     * Therefore we use the size from the address we connected to, which we
     * assume uses the same IP version and thus hopefully this work...
```

[↑ Back to docs](tftp_c_docs.md)

### `connecting`

```
  tftp_connect,                         /* connect_it */
  tftp_multi_statemach,                 /* connecting */
  tftp_doing,                       ...
```

[↑ Back to docs](tftp_c_docs.md)

### `connection`

```
                                struct connectdata *conn,
                                bool dead_connection);
static CURLcode tftp_do(struct Curl_e...
```

[↑ Back to docs](tftp_c_docs.md)

### `connection_check`

```
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,               ...
```

[↑ Back to docs](tftp_c_docs.md)

### `connections`

```

  /* we do not keep TFTP connections up basically because there is none or very
   * little gain for UDP */
```

[↑ Back to docs](tftp_c_docs.md)

### `considers`

```

    /* TFTP considers data block size < 512 bytes as an end of session. So
     * in some cases we must wait for additional data to build full (512 b...
```

[↑ Back to docs](tftp_c_docs.md)

### `const`

```

const struct Curl_handler Curl_handler_tftp = {
  "tftp",                               /* scheme */
```

[↑ Back to docs](tftp_c_docs.md)

### `contain`

```

  /* if OACK does not contain blksize option, the default (512) must be used */
  state->blksize = TFTP_BLKSIZE_DEFAULT;
```

[↑ Back to docs](tftp_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tftp_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `could`

```
      else if(blksize > state->requested_blksize) {
        /* could realloc pkt buffers here, but the spec does not call out
         * support for t...
```

[↑ Back to docs](tftp_c_docs.md)

### `count`

```
  case TFTP_EVENT_TIMEOUT: /* Resend the first packet out */
    /* Increment the retry counter, quit if over the limit */
    state->retries++;
```

[↑ Back to docs](tftp_c_docs.md)

### `counter`

```
  case TFTP_EVENT_TIMEOUT: /* Resend the first packet out */
    /* Increment the retry counter, quit if over the limit */
    state->retries++;
```

[↑ Back to docs](tftp_c_docs.md)

### `counters`

```
    if(NEXT_BLOCKNUM(state->block) == rblock) {
      /* This is the expected block. Reset counters and ACK it. */
      state->retries = 0;
```

[↑ Back to docs](tftp_c_docs.md)

### `csize`

```

static CURLcode tftp_option_add(struct tftp_state_data *state, size_t *csize,
                                char *buf, const char *option)
```

[↑ Back to docs](tftp_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](tftp_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](tftp_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](tftp_c_docs.md)

### `curl_socket_t`

```
  struct Curl_easy *data;
  curl_socket_t   sockfd;
  int             retries;
```

[↑ Back to docs](tftp_c_docs.md)

### `curl_socklen_t`

```
  struct Curl_sockaddr_storage   remote_addr;
  curl_socklen_t  remote_addrlen;
  int             rbytes;
```

[↑ Back to docs](tftp_c_docs.md)

### `current`

```
  struct SingleRequest *k = &data->req;
  size_t cb; /* Bytes currently read */
  char buffer[STRERROR_LEN];
```

[↑ Back to docs](tftp_c_docs.md)

### `currently`

```
  struct SingleRequest *k = &data->req;
  size_t cb; /* Bytes currently read */
  char buffer[STRERROR_LEN];
```

[↑ Back to docs](tftp_c_docs.md)

### `custom`

```
    /* If not already bound, bind to any interface, random UDP port. If it is
     * reused or a custom local port was desired, this has already been ...
```

[↑ Back to docs](tftp_c_docs.md)


## D

### `DATA`

```
  TFTP_EVENT_WRQ = 2,
  TFTP_EVENT_DATA = 3,
  TFTP_EVENT_ACK = 4,
```

[↑ Back to docs](tftp_c_docs.md)

### `DEBUGF`

```
  case TFTP_STATE_START:
    DEBUGF(infof(data, "TFTP_STATE_START"));
    result = tftp_send_first(state, event);
```

[↑ Back to docs](tftp_c_docs.md)

### `DOING`

```
  else if(!result) {
    /* The multi code does not have this logic for the DOING state so we
       provide it for TFTP since it may do the entire tr...
```

[↑ Back to docs](tftp_c_docs.md)

### `DOing`

```
 *
 * Called from multi.c while DOing
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `Decide`

```
          " Retries = %d", NEXT_BLOCKNUM(state->block), state->retries);
    /* Decide if we have had enough */
    if(state->retries > state->retry_m...
```

[↑ Back to docs](tftp_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `data`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](tftp_c_docs.md)

### `dead`

```
                                struct connectdata *conn,
                                bool dead_connection);
static CURLcode tftp_do(struct Curl_e...
```

[↑ Back to docs](tftp_c_docs.md)

### `dead_connection`

```
                                struct connectdata *conn,
                                bool dead_connection);
static CURLcode tftp_do(struct Curl_e...
```

[↑ Back to docs](tftp_c_docs.md)

### `declarations`

```

/* Forward declarations */
static CURLcode tftp_rx(struct tftp_state_data *state, tftp_event_t event);
```

[↑ Back to docs](tftp_c_docs.md)

### `default`

```

  /* if OACK does not contain blksize option, the default (512) must be used */
  state->blksize = TFTP_BLKSIZE_DEFAULT;
```

[↑ Back to docs](tftp_c_docs.md)

### `define`

```
/* RFC2348 allows the block size to be negotiated */
#define TFTP_BLKSIZE_DEFAULT 512
#define TFTP_OPTION_BLKSIZE "blksize"
```

[↑ Back to docs](tftp_c_docs.md)

### `defport`

```
  ZERO_NULL,                            /* attach connection */
  PORT_TFTP,                            /* defport */
  CURLPROTO_TFTP,               ...
```

[↑ Back to docs](tftp_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tftp_c_docs.md)

### `describes`

```
    }
    /* As RFC3617 describes the separator slash is not actually part of the
       filename so we skip the always-present first letter of the pa...
```

[↑ Back to docs](tftp_c_docs.md)

### `desired`

```
    /* If not already bound, bind to any interface, random UDP port. If it is
     * reused or a custom local port was desired, this has already been ...
```

[↑ Back to docs](tftp_c_docs.md)

### `destination`

```
      else
        strcpy(buf, "0"); /* the destination is large enough */

```

[↑ Back to docs](tftp_c_docs.md)

### `disconnect`

```
static CURLcode tftp_connect(struct Curl_easy *data, bool *done);
static CURLcode tftp_disconnect(struct Curl_easy *data,
                            ...
```

[↑ Back to docs](tftp_c_docs.md)

### `dispatcher`

```
 *
 * The tftp state machine event dispatcher
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tftp_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tftp_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tftp_c_docs.md)

### `do_it`

```
  tftp_setup_connection,                /* setup_connection */
  tftp_do,                              /* do_it */
  tftp_done,                       ...
```

[↑ Back to docs](tftp_c_docs.md)

### `do_more`

```
  tftp_done,                            /* done */
  ZERO_NULL,                            /* do_more */
  tftp_connect,                         /* co...
```

[↑ Back to docs](tftp_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `does`

```

  /* if OACK does not contain blksize option, the default (512) must be used */
  state->blksize = TFTP_BLKSIZE_DEFAULT;
```

[↑ Back to docs](tftp_c_docs.md)

### `doing`

```
static CURLcode tftp_multi_statemach(struct Curl_easy *data, bool *done);
static CURLcode tftp_doing(struct Curl_easy *data, bool *dophase_done);
stat...
```

[↑ Back to docs](tftp_c_docs.md)

### `doing_getsock`

```
  tftp_getsock,                         /* proto_getsock */
  tftp_getsock,                         /* doing_getsock */
  ZERO_NULL,                  ...
```

[↑ Back to docs](tftp_c_docs.md)

### `domore_getsock`

```
  tftp_getsock,                         /* doing_getsock */
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                 ...
```

[↑ Back to docs](tftp_c_docs.md)

### `done`

```
static CURLcode tftp_tx(struct tftp_state_data *state, tftp_event_t event);
static CURLcode tftp_connect(struct Curl_easy *data, bool *done);
static C...
```

[↑ Back to docs](tftp_c_docs.md)

### `dophase_done`

```
static CURLcode tftp_multi_statemach(struct Curl_easy *data, bool *done);
static CURLcode tftp_doing(struct Curl_easy *data, bool *dophase_done);
stat...
```

[↑ Back to docs](tftp_c_docs.md)

### `downloading`

```
    else {
      /* If we are downloading, send an RRQ */
      setpacketevent(&state->spacket, TFTP_EVENT_RRQ);
```

[↑ Back to docs](tftp_c_docs.md)

### `drop`

```

  /* Compute drop-dead time */
  timeout_ms = Curl_timeleft(state->data, NULL, start);
```

[↑ Back to docs](tftp_c_docs.md)

### `dynamically`

```

  /* done, free dynamically allocated pkt buffers */
  if(state) {
```

[↑ Back to docs](tftp_c_docs.md)


## E

### `Entry`

```
 *
 * Entry point for transfer from tftp_do, starts state mach
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `Event`

```
 *
 * Event handler for the START state
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `else`

```
    maxtime = (time_t)(timeout_ms + 500) / 1000;
  else
    maxtime = 3600; /* use for calculating block timeouts */
```

[↑ Back to docs](tftp_c_docs.md)

### `empty`

```
    case TFTP_EVENT_DATA:
      /* Do not pass to the client empty or retransmitted packets */
      if(state->rbytes > 4 &&
```

[↑ Back to docs](tftp_c_docs.md)

### `encountered`

```

  /* If we have encountered an error */
  if(state)
```

[↑ Back to docs](tftp_c_docs.md)

### `end`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](tftp_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif
#ifdef HAVE_NETDB_H
```

[↑ Back to docs](tftp_c_docs.md)

### `enough`

```
      else
        strcpy(buf, "0"); /* the destination is large enough */

```

[↑ Back to docs](tftp_c_docs.md)

### `entire`

```
    /* The multi code does not have this logic for the DOING state so we
       provide it for TFTP since it may do the entire transfer in this
      ...
```

[↑ Back to docs](tftp_c_docs.md)

### `enum`

```

typedef enum {
  TFTP_MODE_NETASCII = 0,
```

[↑ Back to docs](tftp_c_docs.md)

### `eos`

```
  char *bufptr;
  bool eos;

```

[↑ Back to docs](tftp_c_docs.md)

### `error`

```
#include "connect.h"
#include "strerror.h"
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
```

[↑ Back to docs](tftp_c_docs.md)

### `escape`

```
#include "select.h"
#include "escape.h"

```

[↑ Back to docs](tftp_c_docs.md)

### `even`

```
  TFTP_EVENT_TIMEOUT
} tftp_event_t;

```

[↑ Back to docs](tftp_c_docs.md)

### `event`

```
  TFTP_EVENT_TIMEOUT
} tftp_event_t;

```

[↑ Back to docs](tftp_c_docs.md)

### `exact`

```
     * have, but we learned that at least Tru64, AIX and IRIX *requires* the
     * size of that argument to match the exact size of a 'sockaddr_in' s...
```

[↑ Back to docs](tftp_c_docs.md)

### `expect`

```
  case TFTP_EVENT_DATA:
    /* Is this the block we expect? */
    rblock = getrpacketblock(&state->rpacket);
```

[↑ Back to docs](tftp_c_docs.md)

### `expected`

```
    if(NEXT_BLOCKNUM(state->block) == rblock) {
      /* This is the expected block. Reset counters and ACK it. */
      state->retries = 0;
```

[↑ Back to docs](tftp_c_docs.md)

### `expecting`

```
      infof(data,
            "Received unexpected DATA packet block %d, expecting block %d",
            rblock, NEXT_BLOCKNUM(state->block));
```

[↑ Back to docs](tftp_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `extension`

```

  /* TFTP URLs support an extension like ";mode=<typecode>" that
   * we will try to get now! */
```

[↑ Back to docs](tftp_c_docs.md)


## F

### `FALSE`

```
  timediff_t timeout_ms;
  bool start = (state->state == TFTP_STATE_START) ? TRUE : FALSE;

```

[↑ Back to docs](tftp_c_docs.md)

### `FIRSTSOCKET`

```
  state->data = data;
  state->sockfd = conn->sock[FIRSTSOCKET];
  state->state = TFTP_STATE_START;
```

[↑ Back to docs](tftp_c_docs.md)

### `Forward`

```

/* Forward declarations */
static CURLcode tftp_rx(struct tftp_state_data *state, tftp_event_t event);
```

[↑ Back to docs](tftp_c_docs.md)

### `fail`

```
    /* time-out, bail out, go home */
    failf(state->data, "Connection time-out");
    return CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](tftp_c_docs.md)

### `failed`

```
      char buffer[STRERROR_LEN];
      failf(data, "bind() failed; %s",
            Curl_strerror(SOCKERRNO, buffer, sizeof(buffer)));
```

[↑ Back to docs](tftp_c_docs.md)

### `failf`

```
    /* time-out, bail out, go home */
    failf(state->data, "Connection time-out");
    return CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](tftp_c_docs.md)

### `fallback`

```
  need_blksize = blksize;
  /* default size is the fallback when no OACK is received */
  if(need_blksize < TFTP_BLKSIZE_DEFAULT)
```

[↑ Back to docs](tftp_c_docs.md)

### `family`

```
  CURLPROTO_TFTP,                       /* protocol */
  CURLPROTO_TFTP,                       /* family */
  PROTOPT_NOTCPPROXY | PROTOPT_NOURLQUERY ...
```

[↑ Back to docs](tftp_c_docs.md)

### `field`

```
      free(filename);
      return CURLE_TFTP_ILLEGAL; /* too long filename field */
    }
```

[↑ Back to docs](tftp_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tftp_c_docs.md)

### `filename`

```
  const char *mode = "octet";
  char *filename;
  struct Curl_easy *data = state->data;
```

[↑ Back to docs](tftp_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](tftp_c_docs.md)

### `finished`

```
  case TFTP_STATE_FIN:
    infof(data, "%s", "TFTP finished");
    break;
```

[↑ Back to docs](tftp_c_docs.md)

### `fires`

```
 *
 * Called once select fires and data is ready on the socket
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `first`

```
 *
 * tftp_set_send_first
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `flag`

```
  CURLPROTO_TFTP,                       /* family */
  PROTOPT_NOTCPPROXY | PROTOPT_NOURLQUERY /* flags */
};
```

[↑ Back to docs](tftp_c_docs.md)

### `flags`

```
  CURLPROTO_TFTP,                       /* family */
  PROTOPT_NOTCPPROXY | PROTOPT_NOURLQUERY /* flags */
};
```

[↑ Back to docs](tftp_c_docs.md)

### `for`

```
#include "strerror.h"
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
#include "multiif.h"
```

[↑ Back to docs](tftp_c_docs.md)

### `free`

```
      failf(data, "TFTP filename too long");
      free(filename);
      return CURLE_TFTP_ILLEGAL; /* too long filename field */
```

[↑ Back to docs](tftp_c_docs.md)

### `from`

```

/* from RFC2349: */
#define TFTP_OPTION_TSIZE    "tsize"
```

[↑ Back to docs](tftp_c_docs.md)

### `fromaddr`

```
{
  struct Curl_sockaddr_storage fromaddr;
  curl_socklen_t        fromlen;
```

[↑ Back to docs](tftp_c_docs.md)

### `fromlen`

```
  struct Curl_sockaddr_storage fromaddr;
  curl_socklen_t        fromlen;
  CURLcode              result = CURLE_OK;
```

[↑ Back to docs](tftp_c_docs.md)

### `full`

```

    /* Check if completed (That is, a less than full packet is received) */
    if(state->rbytes < (ssize_t)state->blksize + 4) {
```

[↑ Back to docs](tftp_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tftp_c_docs.md)


## G

### `GETSOCK_READSOCK`

```
  socks[0] = conn->sock[FIRSTSOCKET];
  return GETSOCK_READSOCK(0);
}
```

[↑ Back to docs](tftp_c_docs.md)

### `gain`

```
    else if(state->block == rblock) {
      /* This is the last recently received block again. Log it and ACK it
         again. */
```

[↑ Back to docs](tftp_c_docs.md)

### `get`

```
static CURLcode tftp_doing(struct Curl_easy *data, bool *dophase_done);
static int tftp_getsock(struct Curl_easy *data, struct connectdata *conn,
    ...
```

[↑ Back to docs](tftp_c_docs.md)

### `getrpacketblock`

```

static unsigned short getrpacketblock(const struct tftp_packet *packet)
{
```

[↑ Back to docs](tftp_c_docs.md)

### `getrpacketevent`

```

static unsigned short getrpacketevent(const struct tftp_packet *packet)
{
```

[↑ Back to docs](tftp_c_docs.md)

### `getsock`

```
static CURLcode tftp_doing(struct Curl_easy *data, bool *dophase_done);
static int tftp_getsock(struct Curl_easy *data, struct connectdata *conn,
    ...
```

[↑ Back to docs](tftp_c_docs.md)

### `given`

```
  else {
    /* The event is given by the TFTP packet time */
    unsigned short event = getrpacketevent(&state->rpacket);
```

[↑ Back to docs](tftp_c_docs.md)

### `giving`

```
        if(state->retries>state->retry_max) {
          failf(data, "tftp_tx: giving up waiting for block %d ack",
                state->block);
```

[↑ Back to docs](tftp_c_docs.md)

### `good`

```
    /* do not bother with the return code, but if the socket is still up we
     * should be a good TFTP client and let the server know we are done */...
```

[↑ Back to docs](tftp_c_docs.md)

### `got`

```

/* RFC2348 allows the block size to be negotiated */
#define TFTP_BLKSIZE_DEFAULT 512
```

[↑ Back to docs](tftp_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](tftp_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](tftp_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](tftp_c_docs.md)

### `HAVE_NET_IF_H`

```
#endif
#ifdef HAVE_NET_IF_H
#include <net/if.h>
```

[↑ Back to docs](tftp_c_docs.md)

### `HAVE_SYS_IOCTL_H`

```
#endif
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
```

[↑ Back to docs](tftp_c_docs.md)

### `HAVE_SYS_PARAM_H`

```

#ifdef HAVE_SYS_PARAM_H
#include <sys/param.h>
```

[↑ Back to docs](tftp_c_docs.md)

### `Handle`

```
 *
 * Handle single RX socket event and return
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `had`

```
          " Retries = %d", NEXT_BLOCKNUM(state->block), state->retries);
    /* Decide if we have had enough */
    if(state->retries > state->retry_m...
```

[↑ Back to docs](tftp_c_docs.md)

### `handle`

```
/*
 * TFTP protocol handler.
 */
```

[↑ Back to docs](tftp_c_docs.md)

### `handler`

```
/*
 * TFTP protocol handler.
 */
```

[↑ Back to docs](tftp_c_docs.md)

### `has`

```
static CURLcode tftp_multi_statemach(struct Curl_easy *data, bool *done);
static CURLcode tftp_doing(struct Curl_easy *data, bool *dophase_done);
stat...
```

[↑ Back to docs](tftp_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tftp_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `here`

```
      else if(blksize > state->requested_blksize) {
        /* could realloc pkt buffers here, but the spec does not call out
         * support for t...
```

[↑ Back to docs](tftp_c_docs.md)

### `home`

```
  if(timeout_ms < 0) {
    /* time-out, bail out, go home */
    failf(state->data, "Connection time-out");
```

[↑ Back to docs](tftp_c_docs.md)

### `hopefully`

```
     * Therefore we use the size from the address we connected to, which we
     * assume uses the same IP version and thus hopefully this works for b...
```

[↑ Back to docs](tftp_c_docs.md)

### `host`

```
  if(!type)
    type = strstr(conn->host.rawalloc, ";mode=");

```

[↑ Back to docs](tftp_c_docs.md)

### `hostname`

```
    char command;
    *type = 0;                   /* it was in the middle of the hostname */
    command = Curl_raw_toupper(type[6]);
```

[↑ Back to docs](tftp_c_docs.md)

### `how`

```
    failf(data, "Received too short packet");
    /* Not a timeout, but how best to handle it? */
    state->event = TFTP_EVENT_TIMEOUT;
```

[↑ Back to docs](tftp_c_docs.md)

### `hpa`

```
      if(rblock != state->block &&
         /* There is a bug in tftpd-hpa that causes it to send us an ack for
          * 65535 when the block numbe...
```

[↑ Back to docs](tftp_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tftp_c_docs.md)


## I

### `IPv4`

```
     * size of that argument to match the exact size of a 'sockaddr_in' struct
     * when running IPv4-only.
     *
```

[↑ Back to docs](tftp_c_docs.md)

### `IPv6`

```
     * We once used the size of the local_addr struct as the third argument
     * for bind() to better work with IPv6 or whatever size the struct cou...
```

[↑ Back to docs](tftp_c_docs.md)

### `IRIX`

```
     * for bind() to better work with IPv6 or whatever size the struct could
     * have, but we learned that at least Tru64, AIX and IRIX *requires* ...
```

[↑ Back to docs](tftp_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `Increment`

```
  case TFTP_EVENT_TIMEOUT: /* Resend the first packet out */
    /* Increment the retry counter, quit if over the limit */
    state->retries++;
```

[↑ Back to docs](tftp_c_docs.md)

### `Internal`

```
    DEBUGF(infof(data, "STATE: %d", state->state));
    failf(data, "%s", "Internal state machine error");
    result = CURLE_TFTP_ILLEGAL;
```

[↑ Back to docs](tftp_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](tftp_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_TFTP

```

[↑ Back to docs](tftp_c_docs.md)

### `ignored`

```

      /* tsize should be ignored on upload: Who cares about the size of the
         remote file? */
```

[↑ Back to docs](tftp_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](tftp_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](tftp_c_docs.md)

### `infilesize`

```
      setpacketevent(&state->spacket, TFTP_EVENT_WRQ);
      if(data->state.infilesize != -1)
        Curl_pgrsSetUploadSize(data, data->state.infiles...
```

[↑ Back to docs](tftp_c_docs.md)

### `infof`

```

  infof(state->data,
        "set timeouts for state %d; Total % " CURL_FORMAT_CURL_OFF_T
```

[↑ Back to docs](tftp_c_docs.md)

### `init`

```

  /* init RX time */
  state->rx_time = time(NULL);
```

[↑ Back to docs](tftp_c_docs.md)

### `initiates`

```
 *
 * This callback initiates the TFTP transfer
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](tftp_c_docs.md)

### `interface`

```
  if(!conn->bits.bound) {
    /* If not already bound, bind to any interface, random UDP port. If it is
     * reused or a custom local port was desir...
```

[↑ Back to docs](tftp_c_docs.md)

### `internal`

```

  /* The remaining error codes are internal to curl */
  TFTP_ERR_NONE = -100,
```

[↑ Back to docs](tftp_c_docs.md)

### `interval`

```

  /* Compute the re-ACK interval to suit the timeout */
  state->retry_time = (int)(timeout/state->retry_max);
```

[↑ Back to docs](tftp_c_docs.md)

### `invalid`

```
      if(!blksize) {
        failf(data, "invalid blocksize value in OACK packet");
        return CURLE_TFTP_ILLEGAL;
```

[↑ Back to docs](tftp_c_docs.md)

### `ioctl`

```
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
#endif
```

[↑ Back to docs](tftp_c_docs.md)


## J

### `just`

```
    else {
      /* totally unexpected, just log it */
      infof(data,
```

[↑ Back to docs](tftp_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `keep`

```

  /* we do not keep TFTP connections up basically because there is none or very
   * little gain for UDP */
```

[↑ Back to docs](tftp_c_docs.md)

### `know`

```
  case TFTP_EVENT_OACK:
    /* ACK option acknowledgement so we can move on to data */
    state->block = 0;
```

[↑ Back to docs](tftp_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `Log`

```
    else if(state->block == rblock) {
      /* This is the last recently received block again. Log it and ACK it
         again. */
```

[↑ Back to docs](tftp_c_docs.md)

### `large`

```
      if(blksize > TFTP_BLKSIZE_MAX) {
        failf(data, "%s (%d)", "blksize is larger than max supported",
              TFTP_BLKSIZE_MAX);
```

[↑ Back to docs](tftp_c_docs.md)

### `larger`

```
      if(blksize > TFTP_BLKSIZE_MAX) {
        failf(data, "%s (%d)", "blksize is larger than max supported",
              TFTP_BLKSIZE_MAX);
```

[↑ Back to docs](tftp_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](tftp_c_docs.md)

### `learned`

```
     * for bind() to better work with IPv6 or whatever size the struct could
     * have, but we learned that at least Tru64, AIX and IRIX *requires* ...
```

[↑ Back to docs](tftp_c_docs.md)

### `least`

```
     * for bind() to better work with IPv6 or whatever size the struct could
     * have, but we learned that at least Tru64, AIX and IRIX *requires* ...
```

[↑ Back to docs](tftp_c_docs.md)

### `len`

```
  struct Curl_sockaddr_storage   remote_addr;
  curl_socklen_t  remote_addrlen;
  int             rbytes;
```

[↑ Back to docs](tftp_c_docs.md)

### `length`

```

  /* Sanity check packet length */
  if(state->rbytes < 4) {
```

[↑ Back to docs](tftp_c_docs.md)

### `less`

```

    /* Check if completed (That is, a less than full packet is received) */
    if(state->rbytes < (ssize_t)state->blksize + 4) {
```

[↑ Back to docs](tftp_c_docs.md)

### `let`

```
    /* As RFC3617 describes the separator slash is not actually part of the
       filename so we skip the always-present first letter of the path
   ...
```

[↑ Back to docs](tftp_c_docs.md)

### `letter`

```
    /* As RFC3617 describes the separator slash is not actually part of the
       filename so we skip the always-present first letter of the path
   ...
```

[↑ Back to docs](tftp_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tftp_c_docs.md)

### `like`

```
    /* the typecase for the 3rd argument is mostly for systems that do
       not have a size_t argument, like older unixes that want an 'int' */
    ...
```

[↑ Back to docs](tftp_c_docs.md)

### `limit`

```
  case TFTP_EVENT_TIMEOUT: /* Resend the first packet out */
    /* Increment the retry counter, quit if over the limit */
    state->retries++;
```

[↑ Back to docs](tftp_c_docs.md)

### `little`

```
  /* we do not keep TFTP connections up basically because there is none or very
   * little gain for UDP */
  connclose(conn, "TFTP");
```

[↑ Back to docs](tftp_c_docs.md)

### `loc`

```

/* RFC2348 allows the block size to be negotiated */
#define TFTP_BLKSIZE_DEFAULT 512
```

[↑ Back to docs](tftp_c_docs.md)

### `local`

```
  time_t          rx_time;
  struct Curl_sockaddr_storage   local_addr;
  struct Curl_sockaddr_storage   remote_addr;
```

[↑ Back to docs](tftp_c_docs.md)

### `local_addr`

```
  time_t          rx_time;
  struct Curl_sockaddr_storage   local_addr;
  struct Curl_sockaddr_storage   remote_addr;
```

[↑ Back to docs](tftp_c_docs.md)

### `log`

```
    else {
      /* totally unexpected, just log it */
      infof(data,
```

[↑ Back to docs](tftp_c_docs.md)

### `logic`

```
  else if(!result) {
    /* The multi code does not have this logic for the DOING state so we
       provide it for TFTP since it may do the entire tr...
```

[↑ Back to docs](tftp_c_docs.md)

### `long`

```
    if(checkprefix(TFTP_OPTION_BLKSIZE, option)) {
      long blksize;

```

[↑ Back to docs](tftp_c_docs.md)


## M

### `Malformed`

```
    if(!tmp) {
      failf(data, "Malformed ACK packet, rejecting");
      return CURLE_TFTP_ILLEGAL;
```

[↑ Back to docs](tftp_c_docs.md)

### `mach`

```
                                      struct connectdata *conn);
static CURLcode tftp_multi_statemach(struct Curl_easy *data, bool *done);
static CURL...
```

[↑ Back to docs](tftp_c_docs.md)

### `machine`

```
 *
 * Set timeouts based on state machine state.
 * Use user provided connect timeouts until DATA or ACK
```

[↑ Back to docs](tftp_c_docs.md)

### `match`

```
     * have, but we learned that at least Tru64, AIX and IRIX *requires* the
     * size of that argument to match the exact size of a 'sockaddr_in' s...
```

[↑ Back to docs](tftp_c_docs.md)

### `max`

```
  int             retry_time;
  int             retry_max;
  time_t          rx_time;
```

[↑ Back to docs](tftp_c_docs.md)

### `maximum`

```
        state->retries++;
        /* Bail out if over the maximum */
        if(state->retries>state->retry_max) {
```

[↑ Back to docs](tftp_c_docs.md)

### `maxlen`

```

static size_t tftp_strnlen(const char *string, size_t maxlen)
{
```

[↑ Back to docs](tftp_c_docs.md)

### `maxtime`

```
{
  time_t maxtime, timeout;
  timediff_t timeout_ms;
```

[↑ Back to docs](tftp_c_docs.md)

### `maxtry`

```
        "set timeouts for state %d; Total % " CURL_FORMAT_CURL_OFF_T
        ", retry %d maxtry %d",
        (int)state->state, timeout_ms, state->ret...
```

[↑ Back to docs](tftp_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tftp_c_docs.md)

### `memchr`

```
{
  const char *end = memchr(string, '\0', maxlen);
  return end ? (size_t) (end - string) : maxlen;
```

[↑ Back to docs](tftp_c_docs.md)

### `memcpy`

```
  if(state->remote_addrlen == 0) {
    memcpy(&state->remote_addr, &fromaddr, fromlen);
    state->remote_addrlen = fromlen;
```

[↑ Back to docs](tftp_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](tftp_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tftp_c_docs.md)

### `meter`

```
    }
    /* Update the progress meter */
    k->writebytecount += state->sbytes;
```

[↑ Back to docs](tftp_c_docs.md)

### `middle`

```
    char command;
    *type = 0;                   /* it was in the middle of the hostname */
    command = Curl_raw_toupper(type[6]);
```

[↑ Back to docs](tftp_c_docs.md)

### `min`

```
      else if(blksize < TFTP_BLKSIZE_MIN) {
        failf(data, "%s (%d)", "blksize is smaller than min supported",
              TFTP_BLKSIZE_MIN);
```

[↑ Back to docs](tftp_c_docs.md)

### `mode`

```
  TFTP_MODE_OCTET
} tftp_mode_t;

```

[↑ Back to docs](tftp_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tftp_c_docs.md)

### `mostly`

```

    /* the typecase for the 3rd argument is mostly for systems that do
       not have a size_t argument, like older unixes that want an 'int' */
```

[↑ Back to docs](tftp_c_docs.md)

### `move`

```
  case TFTP_EVENT_OACK:
    /* ACK option acknowledgement so we can move on to data */
    state->block = 0;
```

[↑ Back to docs](tftp_c_docs.md)

### `msnprintf`

```

    msnprintf((char *)state->spacket.data + 2,
              state->blksize,
```

[↑ Back to docs](tftp_c_docs.md)

### `multi`

```
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
#include "multiif.h"
#include "url.h"
```

[↑ Back to docs](tftp_c_docs.md)

### `multiif`

```
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
#include "multiif.h"
#include "url.h"
```

[↑ Back to docs](tftp_c_docs.md)

### `must`

```

  /* if OACK does not contain blksize option, the default (512) must be used */
  state->blksize = TFTP_BLKSIZE_DEFAULT;
```

[↑ Back to docs](tftp_c_docs.md)


## N

### `NETASCII`

```
typedef enum {
  TFTP_MODE_NETASCII = 0,
  TFTP_MODE_OCTET
```

[↑ Back to docs](tftp_c_docs.md)

### `NEXT_BLOCKNUM`

```
   boundary */
#define NEXT_BLOCKNUM(x) (((x) + 1)&0xffff)

```

[↑ Back to docs](tftp_c_docs.md)

### `NULL`

```
  tftp_done,                            /* done */
  ZERO_NULL,                            /* do_more */
  tftp_connect,                         /* co...
```

[↑ Back to docs](tftp_c_docs.md)

### `Not`

```
    failf(data, "Received too short packet");
    /* Not a timeout, but how best to handle it? */
    state->event = TFTP_EVENT_TIMEOUT;
```

[↑ Back to docs](tftp_c_docs.md)

### `need_blksize`

```
  int blksize;
  int need_blksize;
  struct connectdata *conn = data->conn;
```

[↑ Back to docs](tftp_c_docs.md)

### `needs`

```

/* the next blocknum is x + 1 but it needs to wrap at an unsigned 16bit
   boundary */
```

[↑ Back to docs](tftp_c_docs.md)

### `negotiated`

```

/* RFC2348 allows the block size to be negotiated */
#define TFTP_BLKSIZE_DEFAULT 512
```

[↑ Back to docs](tftp_c_docs.md)

### `net`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](tftp_c_docs.md)

### `netascii`

```
  if(data->state.prefer_ascii)
    mode = "netascii";

```

[↑ Back to docs](tftp_c_docs.md)

### `netdb`

```
#ifdef HAVE_NETDB_H
#include <netdb.h>
#endif
```

[↑ Back to docs](tftp_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](tftp_c_docs.md)

### `never`

```
  TFTP_ERR_EXISTS,
  TFTP_ERR_NOSUCHUSER,  /* This will never be triggered by this code */

```

[↑ Back to docs](tftp_c_docs.md)

### `next`

```

/* the next blocknum is x + 1 but it needs to wrap at an unsigned 16bit
   boundary */
```

[↑ Back to docs](tftp_c_docs.md)

### `none`

```

  /* we do not keep TFTP connections up basically because there is none or very
   * little gain for UDP */
```

[↑ Back to docs](tftp_c_docs.md)

### `not`

```

  /* if OACK does not contain blksize option, the default (512) must be used */
  state->blksize = TFTP_BLKSIZE_DEFAULT;
```

[↑ Back to docs](tftp_c_docs.md)

### `nothing`

```
      *event = TFTP_EVENT_TIMEOUT;
    state->rx_time = time(NULL); /* update even though we received nothing */
  }
```

[↑ Back to docs](tftp_c_docs.md)

### `now`

```
  case TFTP_EVENT_OACK:
    /* ACK option acknowledgement so we can move on to data */
    state->block = 0;
```

[↑ Back to docs](tftp_c_docs.md)

### `num`

```

typedef enum {
  TFTP_MODE_NETASCII = 0,
```

[↑ Back to docs](tftp_c_docs.md)

### `number`

```

  /* But bound the total number */
  if(state->retry_max<3)
```

[↑ Back to docs](tftp_c_docs.md)


## O

### `OACK`

```
  TFTP_EVENT_ERROR = 5,
  TFTP_EVENT_OACK = 6,
  TFTP_EVENT_TIMEOUT
```

[↑ Back to docs](tftp_c_docs.md)

### `octet`

```
  ssize_t senddata;
  const char *mode = "octet";
  char *filename;
```

[↑ Back to docs](tftp_c_docs.md)

### `off`

```
    default:
      /* switch off ASCII */
      data->state.prefer_ascii = FALSE;
```

[↑ Back to docs](tftp_c_docs.md)

### `older`

```
    /* the typecase for the 3rd argument is mostly for systems that do
       not have a size_t argument, like older unixes that want an 'int' */
    ...
```

[↑ Back to docs](tftp_c_docs.md)

### `once`

```
     *
     * We once used the size of the local_addr struct as the third argument
     * for bind() to better work with IPv6 or whatever size the str...
```

[↑ Back to docs](tftp_c_docs.md)

### `only`

```
     * size of that argument to match the exact size of a 'sockaddr_in' struct
     * when running IPv4-only.
     *
```

[↑ Back to docs](tftp_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tftp_c_docs.md)

### `option`

```

static const char *tftp_option_get(const char *buf, size_t len,
                                   const char **option, const char **value)
```

[↑ Back to docs](tftp_c_docs.md)

### `optional`

```

    /* optional addition of TFTP options */
    if(!data->set.tftp_no_options) {
```

[↑ Back to docs](tftp_c_docs.md)

### `options`

```

    /* optional addition of TFTP options */
    if(!data->set.tftp_no_options) {
```

[↑ Back to docs](tftp_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](tftp_c_docs.md)

### `org`

```
          * 0, also accept 65535. See
          * https://www.syslinux.org/archives/2010-September/015612.html
          * */
```

[↑ Back to docs](tftp_c_docs.md)

### `our`

```
  else {
    /* no timeouts to handle, check our socket */
    int rc = SOCKET_READABLE(state->sockfd, 0);
```

[↑ Back to docs](tftp_c_docs.md)

### `out`

```
#define TFTP_OPTION_TSIZE    "tsize"
#define TFTP_OPTION_INTERVAL "timeout"

```

[↑ Back to docs](tftp_c_docs.md)

### `over`

```
  case TFTP_EVENT_TIMEOUT: /* Resend the first packet out */
    /* Increment the retry counter, quit if over the limit */
    state->retries++;
```

[↑ Back to docs](tftp_c_docs.md)


## P

### `PORT_TFTP`

```
  ZERO_NULL,                            /* attach connection */
  PORT_TFTP,                            /* defport */
  CURLPROTO_TFTP,               ...
```

[↑ Back to docs](tftp_c_docs.md)

### `PROTOPT_NOTCPPROXY`

```
  CURLPROTO_TFTP,                       /* family */
  PROTOPT_NOTCPPROXY | PROTOPT_NOURLQUERY /* flags */
};
```

[↑ Back to docs](tftp_c_docs.md)

### `PROTOPT_NOURLQUERY`

```
  CURLPROTO_TFTP,                       /* family */
  PROTOPT_NOTCPPROXY | PROTOPT_NOURLQUERY /* flags */
};
```

[↑ Back to docs](tftp_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tftp_c_docs.md)

### `packet`

```

struct tftp_packet {
  unsigned char *data;
```

[↑ Back to docs](tftp_c_docs.md)

### `packets`

```
    case TFTP_EVENT_DATA:
      /* Do not pass to the client empty or retransmitted packets */
      if(state->rbytes > 4 &&
```

[↑ Back to docs](tftp_c_docs.md)

### `param`

```
#ifdef HAVE_SYS_PARAM_H
#include <sys/param.h>
#endif
```

[↑ Back to docs](tftp_c_docs.md)

### `parsed`

```
      state->blksize = (int)blksize;
      infof(data, "%s (%d) %s (%d)", "blksize parsed from OACK",
            state->blksize, "requested", state->...
```

[↑ Back to docs](tftp_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tftp_c_docs.md)

### `pass`

```
    case TFTP_EVENT_DATA:
      /* Do not pass to the client empty or retransmitted packets */
      if(state->rbytes > 4 &&
```

[↑ Back to docs](tftp_c_docs.md)

### `path`

```
    /* As RFC3617 describes the separator slash is not actually part of the
       filename so we skip the always-present first letter of the path
   ...
```

[↑ Back to docs](tftp_c_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tftp_c_docs.md)

### `perfect`

```
    failf(data, "%s", "tftp_rx: internal error");
    return CURLE_TFTP_ILLEGAL; /* not really the perfect return code for
                           ...
```

[↑ Back to docs](tftp_c_docs.md)

### `perform_getsock`

```
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                            /* perform_getsock */
  tftp_disconnect,         ...
```

[↑ Back to docs](tftp_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tftp_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tftp_c_docs.md)

### `phase`

```
static CURLcode tftp_multi_statemach(struct Curl_easy *data, bool *done);
static CURLcode tftp_doing(struct Curl_easy *data, bool *dophase_done);
stat...
```

[↑ Back to docs](tftp_c_docs.md)

### `pkt`

```
      else if(blksize > state->requested_blksize) {
        /* could realloc pkt buffers here, but the spec does not call out
         * support for t...
```

[↑ Back to docs](tftp_c_docs.md)

### `point`

```
 *
 * Entry point for transfer from tftp_do, starts state mach
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `port`

```
  ZERO_NULL,                            /* attach connection */
  PORT_TFTP,                            /* defport */
  CURLPROTO_TFTP,               ...
```

[↑ Back to docs](tftp_c_docs.md)

### `position`

```
      }
      /* since this was a re-send, we remain at the still byte position */
      Curl_pgrsSetUploadCounter(data, k->writebytecount);
```

[↑ Back to docs](tftp_c_docs.md)

### `prefer_ascii`

```
  /* Set ascii mode if -B flag was used */
  if(data->state.prefer_ascii)
    mode = "netascii";
```

[↑ Back to docs](tftp_c_docs.md)

### `premature`

```
static CURLcode tftp_done(struct Curl_easy *data,
                          CURLcode, bool premature);
static CURLcode tftp_setup_connection(struct Cu...
```

[↑ Back to docs](tftp_c_docs.md)

### `present`

```
    /* As RFC3617 describes the separator slash is not actually part of the
       filename so we skip the always-present first letter of the path
   ...
```

[↑ Back to docs](tftp_c_docs.md)

### `previous`

```
    else {
      /* Resend the previous ACK */
      sbytes = sendto(state->sockfd, (void *)state->spacket.data,
```

[↑ Back to docs](tftp_c_docs.md)

### `progress`

```
#include "tftp.h"
#include "progress.h"
#include "connect.h"
```

[↑ Back to docs](tftp_c_docs.md)

### `proto`

```
/*
 * TFTP protocol handler.
 */
```

[↑ Back to docs](tftp_c_docs.md)

### `proto_getsock`

```
  tftp_doing,                           /* doing */
  tftp_getsock,                         /* proto_getsock */
  tftp_getsock,                       ...
```

[↑ Back to docs](tftp_c_docs.md)

### `protocol`

```
/*
 * TFTP protocol handler.
 */
```

[↑ Back to docs](tftp_c_docs.md)


## R

### `RECV_TYPE_ARG3`

```
                                (void *)state->rpacket.data,
                                (RECV_TYPE_ARG3)state->blksize + 4,
                     ...
```

[↑ Back to docs](tftp_c_docs.md)

### `REJECT_ZERO`

```
    result = Curl_urldecode(&state->data->state.up.path[1], 0,
                            &filename, NULL, REJECT_ZERO);
    if(result)
```

[↑ Back to docs](tftp_c_docs.md)

### `RFC2348`

```

/* RFC2348 allows the block size to be negotiated */
#define TFTP_BLKSIZE_DEFAULT 512
```

[↑ Back to docs](tftp_c_docs.md)

### `RFC2349`

```

/* from RFC2349: */
#define TFTP_OPTION_TSIZE    "tsize"
```

[↑ Back to docs](tftp_c_docs.md)

### `RFC3617`

```
    }
    /* As RFC3617 describes the separator slash is not actually part of the
       filename so we skip the always-present first letter of the pa...
```

[↑ Back to docs](tftp_c_docs.md)

### `RRQ`

```
  TFTP_EVENT_INIT = 0,
  TFTP_EVENT_RRQ = 1,
  TFTP_EVENT_WRQ = 2,
```

[↑ Back to docs](tftp_c_docs.md)

### `Receive`

```
         again. */
      infof(data, "Received last DATA packet block %d again.", rblock);
    }
```

[↑ Back to docs](tftp_c_docs.md)

### `Received`

```
         again. */
      infof(data, "Received last DATA packet block %d again.", rblock);
    }
```

[↑ Back to docs](tftp_c_docs.md)

### `Resend`

```
  case TFTP_EVENT_INIT:    /* Send the first packet out */
  case TFTP_EVENT_TIMEOUT: /* Resend the first packet out */
    /* Increment the retry cou...
```

[↑ Back to docs](tftp_c_docs.md)

### `Reset`

```
    if(NEXT_BLOCKNUM(state->block) == rblock) {
      /* This is the expected block. Reset counters and ACK it. */
      state->retries = 0;
```

[↑ Back to docs](tftp_c_docs.md)

### `Retries`

```
    infof(data,
          "Timeout waiting for block %d ACK. Retries = %d",
          NEXT_BLOCKNUM(state->block), state->retries);
```

[↑ Back to docs](tftp_c_docs.md)


## S

### `SEND_4TH_ARG`

```
    sbytes = sendto(state->sockfd, (void *)state->spacket.data,
                    4, SEND_4TH_ARG,
                    (struct sockaddr *)&state->re...
```

[↑ Back to docs](tftp_c_docs.md)

### `SEND_TYPE_ARG3`

```
    senddata = sendto(state->sockfd, (void *)state->spacket.data,
                      (SEND_TYPE_ARG3)sbytes, 0,
                      &data->conn->...
```

[↑ Back to docs](tftp_c_docs.md)

### `SOCKERRNO`

```
      char buffer[STRERROR_LEN];
      failf(data, "%s", Curl_strerror(SOCKERRNO, buffer, sizeof(buffer)));
    }
```

[↑ Back to docs](tftp_c_docs.md)

### `SOCKET_READABLE`

```
    /* no timeouts to handle, check our socket */
    int rc = SOCKET_READABLE(state->sockfd, 0);

```

[↑ Back to docs](tftp_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `START`

```
typedef enum {
  TFTP_STATE_START = 0,
  TFTP_STATE_RX,
```

[↑ Back to docs](tftp_c_docs.md)

### `STATE`

```
typedef enum {
  TFTP_STATE_START = 0,
  TFTP_STATE_RX,
```

[↑ Back to docs](tftp_c_docs.md)

### `STRERROR_LEN`

```
    if(senddata != (ssize_t)sbytes) {
      char buffer[STRERROR_LEN];
      failf(data, "%s", Curl_strerror(SOCKERRNO, buffer, sizeof(buffer)));
```

[↑ Back to docs](tftp_c_docs.md)

### `Sanity`

```

  /* Sanity check packet length */
  if(state->rbytes < 4) {
```

[↑ Back to docs](tftp_c_docs.md)

### `See`

```
          * 65535 when the block number wraps to 0. So when we are expecting
          * 0, also accept 65535. See
          * https://www.syslinux.or...
```

[↑ Back to docs](tftp_c_docs.md)

### `Send`

```

  case TFTP_EVENT_INIT:    /* Send the first packet out */
  case TFTP_EVENT_TIMEOUT: /* Resend the first packet out */
```

[↑ Back to docs](tftp_c_docs.md)

### `September`

```
          * 0, also accept 65535. See
          * https://www.syslinux.org/archives/2010-September/015612.html
          * */
```

[↑ Back to docs](tftp_c_docs.md)

### `Set`

```
 *
 * Set timeouts based on state machine state.
 * Use user provided connect timeouts until DATA or ACK
```

[↑ Back to docs](tftp_c_docs.md)

### `SingleRequest`

```
  CURLcode result = CURLE_OK;
  struct SingleRequest *k = &data->req;
  size_t cb; /* Bytes currently read */
```

[↑ Back to docs](tftp_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tftp_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tftp_c_docs.md)


## T

### `TFTP`

```

#ifndef CURL_DISABLE_TFTP

```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_BLKSIZE_DEFAULT`

```
/* RFC2348 allows the block size to be negotiated */
#define TFTP_BLKSIZE_DEFAULT 512
#define TFTP_OPTION_BLKSIZE "blksize"
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_BLKSIZE_MAX`

```
      }
      if(blksize > TFTP_BLKSIZE_MAX) {
        failf(data, "%s (%d)", "blksize is larger than max supported",
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_BLKSIZE_MIN`

```
      }
      else if(blksize < TFTP_BLKSIZE_MIN) {
        failf(data, "%s (%d)", "blksize is smaller than min supported",
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_ERR_DISKFULL`

```
  TFTP_ERR_PERM,
  TFTP_ERR_DISKFULL,
  TFTP_ERR_ILLEGAL,
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_ERR_EXISTS`

```
  TFTP_ERR_UNKNOWNID,
  TFTP_ERR_EXISTS,
  TFTP_ERR_NOSUCHUSER,  /* This will never be triggered by this code */
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_ERR_ILLEGAL`

```
  TFTP_ERR_DISKFULL,
  TFTP_ERR_ILLEGAL,
  TFTP_ERR_UNKNOWNID,
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_ERR_NONE`

```
  /* The remaining error codes are internal to curl */
  TFTP_ERR_NONE = -100,
  TFTP_ERR_TIMEOUT,
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_ERR_NORESPONSE`

```
  TFTP_ERR_TIMEOUT,
  TFTP_ERR_NORESPONSE
} tftp_error_t;
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_ERR_NOSUCHUSER`

```
  TFTP_ERR_EXISTS,
  TFTP_ERR_NOSUCHUSER,  /* This will never be triggered by this code */

```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_ERR_NOTFOUND`

```
  TFTP_ERR_UNDEF = 0,
  TFTP_ERR_NOTFOUND,
  TFTP_ERR_PERM,
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_ERR_PERM`

```
  TFTP_ERR_NOTFOUND,
  TFTP_ERR_PERM,
  TFTP_ERR_DISKFULL,
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_ERR_TIMEOUT`

```
  TFTP_ERR_NONE = -100,
  TFTP_ERR_TIMEOUT,
  TFTP_ERR_NORESPONSE
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_ERR_UNDEF`

```
typedef enum {
  TFTP_ERR_UNDEF = 0,
  TFTP_ERR_NOTFOUND,
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_ERR_UNKNOWNID`

```
  TFTP_ERR_ILLEGAL,
  TFTP_ERR_UNKNOWNID,
  TFTP_ERR_EXISTS,
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_EVENT_ACK`

```
  TFTP_EVENT_DATA = 3,
  TFTP_EVENT_ACK = 4,
  TFTP_EVENT_ERROR = 5,
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_EVENT_DATA`

```
  TFTP_EVENT_WRQ = 2,
  TFTP_EVENT_DATA = 3,
  TFTP_EVENT_ACK = 4,
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_EVENT_ERROR`

```
  TFTP_EVENT_ACK = 4,
  TFTP_EVENT_ERROR = 5,
  TFTP_EVENT_OACK = 6,
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_EVENT_INIT`

```
  TFTP_EVENT_NONE = -1,
  TFTP_EVENT_INIT = 0,
  TFTP_EVENT_RRQ = 1,
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_EVENT_NONE`

```
typedef enum {
  TFTP_EVENT_NONE = -1,
  TFTP_EVENT_INIT = 0,
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_EVENT_OACK`

```
  TFTP_EVENT_ERROR = 5,
  TFTP_EVENT_OACK = 6,
  TFTP_EVENT_TIMEOUT
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_EVENT_RRQ`

```
  TFTP_EVENT_INIT = 0,
  TFTP_EVENT_RRQ = 1,
  TFTP_EVENT_WRQ = 2,
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_EVENT_TIMEOUT`

```
  TFTP_EVENT_OACK = 6,
  TFTP_EVENT_TIMEOUT
} tftp_event_t;
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_EVENT_WRQ`

```
  TFTP_EVENT_RRQ = 1,
  TFTP_EVENT_WRQ = 2,
  TFTP_EVENT_DATA = 3,
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_MODE_NETASCII`

```
typedef enum {
  TFTP_MODE_NETASCII = 0,
  TFTP_MODE_OCTET
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_MODE_OCTET`

```
  TFTP_MODE_NETASCII = 0,
  TFTP_MODE_OCTET
} tftp_mode_t;
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_OPTION_BLKSIZE`

```
#define TFTP_BLKSIZE_DEFAULT 512
#define TFTP_OPTION_BLKSIZE "blksize"

```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_OPTION_INTERVAL`

```
#define TFTP_OPTION_TSIZE    "tsize"
#define TFTP_OPTION_INTERVAL "timeout"

```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_OPTION_TSIZE`

```
/* from RFC2349: */
#define TFTP_OPTION_TSIZE    "tsize"
#define TFTP_OPTION_INTERVAL "timeout"
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_STATE_FIN`

```
  TFTP_STATE_TX,
  TFTP_STATE_FIN
} tftp_state_t;
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_STATE_RX`

```
  TFTP_STATE_START = 0,
  TFTP_STATE_RX,
  TFTP_STATE_TX,
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_STATE_START`

```
typedef enum {
  TFTP_STATE_START = 0,
  TFTP_STATE_RX,
```

[↑ Back to docs](tftp_c_docs.md)

### `TFTP_STATE_TX`

```
  TFTP_STATE_RX,
  TFTP_STATE_TX,
  TFTP_STATE_FIN
```

[↑ Back to docs](tftp_c_docs.md)

### `TRNSPRT_UDP`

```

  conn->transport = TRNSPRT_UDP;

```

[↑ Back to docs](tftp_c_docs.md)

### `TRUE`

```
  timediff_t timeout_ms;
  bool start = (state->state == TFTP_STATE_START) ? TRUE : FALSE;

```

[↑ Back to docs](tftp_c_docs.md)

### `Tell`

```
    if(*done)
      /* Tell curl we are done */
      Curl_xfer_setup_nop(data);
```

[↑ Back to docs](tftp_c_docs.md)

### `That`

```

    /* Check if completed (That is, a less than full packet is received) */
    if(state->rbytes < (ssize_t)state->blksize + 4) {
```

[↑ Back to docs](tftp_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tftp_c_docs.md)

### `There`

```
      if(rblock != state->block &&
         /* There is a bug in tftpd-hpa that causes it to send us an ack for
          * 65535 when the block numbe...
```

[↑ Back to docs](tftp_c_docs.md)

### `Therefore`

```
     *
     * Therefore we use the size from the address we connected to, which we
     * assume uses the same IP version and thus hopefully this work...
```

[↑ Back to docs](tftp_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tftp_c_docs.md)

### `Timeout`

```
    infof(data,
          "Timeout waiting for block %d ACK. Retries = %d",
          NEXT_BLOCKNUM(state->block), state->retries);
```

[↑ Back to docs](tftp_c_docs.md)

### `Total`

```
  infof(state->data,
        "set timeouts for state %d; Total % " CURL_FORMAT_CURL_OFF_T
        ", retry %d maxtry %d",
```

[↑ Back to docs](tftp_c_docs.md)

### `Translate`

```
 *
 * Translate internal error codes to CURL error codes
 *
```

[↑ Back to docs](tftp_c_docs.md)

### `Tru64`

```
     * for bind() to better work with IPv6 or whatever size the struct could
     * have, but we learned that at least Tru64, AIX and IRIX *requires* ...
```

[↑ Back to docs](tftp_c_docs.md)


## U

### `UDP`

```
  /* we do not keep TFTP connections up basically because there is none or very
   * little gain for UDP */
  connclose(conn, "TFTP");
```

[↑ Back to docs](tftp_c_docs.md)

### `URLs`

```

  /* TFTP URLs support an extension like ";mode=<typecode>" that
   * we will try to get now! */
```

[↑ Back to docs](tftp_c_docs.md)

### `Unexpected`

```
    default:
      failf(data, "%s", "Internal error: Unexpected packet");
      break;
```

[↑ Back to docs](tftp_c_docs.md)

### `Unless`

```
  state->error = TFTP_ERR_NONE;
  state->blksize = TFTP_BLKSIZE_DEFAULT; /* Unless updated by OACK response */
  state->requested_blksize = blksize;
```

[↑ Back to docs](tftp_c_docs.md)

### `Update`

```
    }
    /* Update the progress meter */
    k->writebytecount += state->sbytes;
```

[↑ Back to docs](tftp_c_docs.md)

### `Use`

```
 * Set timeouts based on state machine state.
 * Use user provided connect timeouts until DATA or ACK
 * packet is received, then use user-provided tr...
```

[↑ Back to docs](tftp_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tftp_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tftp_c_docs.md)

### `WRQ`

```
  TFTP_EVENT_RRQ = 1,
  TFTP_EVENT_WRQ = 2,
  TFTP_EVENT_DATA = 3,
```

[↑ Back to docs](tftp_c_docs.md)

### `Who`

```

      /* tsize should be ignored on upload: Who cares about the size of the
         remote file? */
```

[↑ Back to docs](tftp_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tftp_c_docs.md)


## Z

### `ZERO_NULL`

```
  tftp_done,                            /* done */
  ZERO_NULL,                            /* do_more */
  tftp_connect,                         /* co...
```

[↑ Back to docs](tftp_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
