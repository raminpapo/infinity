# Keywords Index: smb.c

**Source:** `third_party/curl/lib/smb.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smb_c_docs.md)

### `API`

```

/* Local API functions */
static CURLcode smb_setup_connection(struct Curl_easy *data,
```

[↑ Back to docs](smb_c_docs.md)

### `Add`

```
  if(nbt_size >= msg_size + 1) {
    /* Add the word count */
    msg_size += 1 + ((unsigned char) buf[msg_size]) * sizeof(unsigned short);
```

[↑ Back to docs](smb_c_docs.md)

### `Append`

```

/* Append a string to an SMB message */
#define MSGCAT(str)                             \
```

[↑ Back to docs](smb_c_docs.md)

### `access`

```
  unsigned int root_fid;
  unsigned int access;
  curl_off_t allocation_size;
```

[↑ Back to docs](smb_c_docs.md)

### `allocation_size`

```
  unsigned int access;
  curl_off_t allocation_size;
  unsigned int ext_file_attributes;
```

[↑ Back to docs](smb_c_docs.md)

### `allowed`

```

  /* Multiple requests are allowed with this connection */
  connkeep(conn, "SMB default");
```

[↑ Back to docs](smb_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smb_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_c_docs.md)

### `andx`

```

struct andx {
  unsigned char command;
```

[↑ Back to docs](smb_c_docs.md)

### `another`

```
  char *path;
  unsigned short tid; /* Even if we connect to the same tree as another */
  unsigned short fid; /* request, the tid will be different *...
```

[↑ Back to docs](smb_c_docs.md)

### `any`

```
  MSGCATNULL(smbc->share);
  MSGCATNULL(SERVICENAME); /* Match any type of service */
  byte_count = p - msg.bytes;
```

[↑ Back to docs](smb_c_docs.md)

### `anyway`

```
  case SMB_CLOSE:
    /* We do not care if the close failed, proceed to tree disconnect anyway */
    next_state = SMB_TREE_DISCONNECT;
```

[↑ Back to docs](smb_c_docs.md)

### `aptr`

```
  /* Check we have a username and password to authenticate with */
  if(!data->state.aptr.user)
    return CURLE_LOGIN_DENIED;
```

[↑ Back to docs](smb_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_c_docs.md)

### `attach`

```
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,                            /* attach connection */
  PORT_SMB,            ...
```

[↑ Back to docs](smb_c_docs.md)

### `authenticate`

```

  /* Check we have a username and password to authenticate with */
  if(!data->state.aptr.user)
```

[↑ Back to docs](smb_c_docs.md)

### `authentication`

```
    if(h->status) {
      connclose(conn, "SMB: authentication failed");
      return CURLE_LOGIN_DENIED;
```

[↑ Back to docs](smb_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smb_c_docs.md)


## B

### `Bill`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 *
```

[↑ Back to docs](smb_c_docs.md)

### `backslashes`

```
  size_t byte_count = strlen(conn->host.name) + strlen(smbc->share);
  byte_count += strlen(SERVICENAME) + 5; /* 2 nulls and 3 backslashes */
  if(byt...
```

[↑ Back to docs](smb_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smb_c_docs.md)

### `bit`

```

  /* Check for a 32-bit nbt header */
  if(smbc->got < sizeof(unsigned int))
```

[↑ Back to docs](smb_c_docs.md)

### `bool`

```
                                     struct connectdata *conn);
static CURLcode smb_connect(struct Curl_easy *data, bool *done);
static CURLcode smb_c...
```

[↑ Back to docs](smb_c_docs.md)

### `break`

```
    conn_state(data, SMB_SETUP);
    break;

```

[↑ Back to docs](smb_c_docs.md)

### `buf`

```
  unsigned short max_number_vcs;
  unsigned int max_buffer_size;
  unsigned int max_raw_size;
```

[↑ Back to docs](smb_c_docs.md)

### `buffer`

```
  unsigned short max_number_vcs;
  unsigned int max_buffer_size;
  unsigned int max_raw_size;
```

[↑ Back to docs](smb_c_docs.md)

### `byte`

```
  unsigned char encryption_key_length;
  unsigned short byte_count;
  char bytes[1];
```

[↑ Back to docs](smb_c_docs.md)

### `byte_count`

```
  unsigned char encryption_key_length;
  unsigned short byte_count;
  char bytes[1];
```

[↑ Back to docs](smb_c_docs.md)

### `bytecount`

```
  curl_off_t offset = data->req.offset;
  curl_off_t upload_size = data->req.size - data->req.bytecount;

```

[↑ Back to docs](smb_c_docs.md)

### `bytes`

```
  unsigned short byte_count;
  char bytes[1];
} PACK;
```

[↑ Back to docs](smb_c_docs.md)

### `bytes_read`

```
  char *buf = smbc->recv_buf;
  ssize_t bytes_read;
  size_t nbt_size;
```

[↑ Back to docs](smb_c_docs.md)

### `bytes_written`

```
  struct smb_conn *smbc = &conn->proto.smbc;
  size_t bytes_written;
  CURLcode result;
```

[↑ Back to docs](smb_c_docs.md)


## C

### `CLIENTNAME`

```
#define MAX_MESSAGE_SIZE  (MAX_PAYLOAD_SIZE + 0x1000)
#define CLIENTNAME        "curl"
#define SERVICENAME       "?????"
```

[↑ Back to docs](smb_c_docs.md)

### `CLIENTWRITE_BODY`

```
      else
        result = Curl_client_write(data, CLIENTWRITE_BODY,
                                   (char *)msg + off + sizeof(unsigned int),
```

[↑ Back to docs](smb_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_c_docs.md)

### `CURLE_AGAIN`

```
    result = Curl_client_read(data, smbc->send_buf, nread, &nread, &eos);
    if(result && result != CURLE_AGAIN)
      return result;
```

[↑ Back to docs](smb_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
      connclose(conn, "SMB: negotiation failed");
      return CURLE_COULDNT_CONNECT;
    }
```

[↑ Back to docs](smb_c_docs.md)

### `CURLE_FILESIZE_EXCEEDED`

```
  if(byte_count > sizeof(msg.bytes))
    return CURLE_FILESIZE_EXCEEDED;

```

[↑ Back to docs](smb_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
  if(!data->state.aptr.user)
    return CURLE_LOGIN_DENIED;

```

[↑ Back to docs](smb_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](smb_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!req)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](smb_c_docs.md)

### `CURLE_READ_ERROR`

```
      if(nbt_size < msg_size)
        return CURLE_READ_ERROR;
    }
```

[↑ Back to docs](smb_c_docs.md)

### `CURLE_RECV_ERROR`

```
    if(h->status || smbc->got < sizeof(struct smb_header) + 14) {
      req->result = CURLE_RECV_ERROR;
      next_state = SMB_CLOSE;
```

[↑ Back to docs](smb_c_docs.md)

### `CURLE_REMOTE_ACCESS_DENIED`

```
      if(h->status == smb_swap32(SMB_ERR_NOACCESS))
        req->result = CURLE_REMOTE_ACCESS_DENIED;
      break;
```

[↑ Back to docs](smb_c_docs.md)

### `CURLE_REMOTE_FILE_NOT_FOUND`

```
    if(h->status) {
      req->result = CURLE_REMOTE_FILE_NOT_FOUND;
      if(h->status == smb_swap32(SMB_ERR_NOACCESS))
```

[↑ Back to docs](smb_c_docs.md)

### `CURLE_SEND_ERROR`

```
    failf(data, "SMB upload needs to know the size up front");
    return CURLE_SEND_ERROR;
  }
```

[↑ Back to docs](smb_c_docs.md)

### `CURLE_UPLOAD_FAILED`

```
    if(h->status || smbc->got < sizeof(struct smb_header) + 6) {
      req->result = CURLE_UPLOAD_FAILED;
      next_state = SMB_CLOSE;
```

[↑ Back to docs](smb_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
  }
  return CURLE_URL_MALFORMAT;
}
```

[↑ Back to docs](smb_c_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```
      if(data->req.size < 0) {
        req->result = CURLE_WEIRD_SERVER_REPLY;
        next_state = SMB_CLOSE;
```

[↑ Back to docs](smb_c_docs.md)

### `CURLPROTO_SMB`

```
  PORT_SMB,                             /* defport */
  CURLPROTO_SMB,                        /* protocol */
  CURLPROTO_SMB,                        /...
```

[↑ Back to docs](smb_c_docs.md)

### `CURLPROTO_SMBS`

```
  PORT_SMBS,                            /* defport */
  CURLPROTO_SMBS,                       /* protocol */
  CURLPROTO_SMB,                        /...
```

[↑ Back to docs](smb_c_docs.md)

### `CURL_DISABLE_SMB`

```

#if !defined(CURL_DISABLE_SMB) && defined(USE_CURL_NTLM_CORE)

```

[↑ Back to docs](smb_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
  struct smb_conn *smbc = &data->conn->proto.smbc;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* For debug purposes */
```

[↑ Back to docs](smb_c_docs.md)

### `CURLcode`

```
/* Local API functions */
static CURLcode smb_setup_connection(struct Curl_easy *data,
                                     struct connectdata *conn);
```

[↑ Back to docs](smb_c_docs.md)

### `Cap`

```
 * Convert a timestamp from the Windows world (100 nsec units from 1 Jan 1601)
 * to Posix time. Cap the output to fit within a time_t.
 */
```

[↑ Back to docs](smb_c_docs.md)

### `Check`

```

  /* Check we have a username and password to authenticate with */
  if(!data->state.aptr.user)
```

[↑ Back to docs](smb_c_docs.md)

### `Convert`

```
/*
 * Convert a timestamp from the Windows world (100 nsec units from 1 Jan 1601)
 * to Posix time. Cap the output to fit within a time_t.
```

[↑ Back to docs](smb_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_client_read`

```

    result = Curl_client_read(data, smbc->send_buf, nread, &nread, &eos);
    if(result && result != CURLE_AGAIN)
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_client_write`

```
      else
        result = Curl_client_write(data, CLIENTWRITE_BODY,
                                   (char *)msg + off + sizeof(unsigned int),
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_conn_connect`

```
      bool ssl_done = FALSE;
      result = Curl_conn_connect(data, FIRSTSOCKET, FALSE, &ssl_done);
      if(result && result != CURLE_AGAIN)
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_easy`

```
/* Local API functions */
static CURLcode smb_setup_connection(struct Curl_easy *data,
                                     struct connectdata *conn);
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_handler`

```
 */
const struct Curl_handler Curl_handler_smb = {
  "smb",                                /* scheme */
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_handler_smb`

```
 */
const struct Curl_handler Curl_handler_smb = {
  "smb",                                /* scheme */
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_handler_smbs`

```
 */
const struct Curl_handler Curl_handler_smbs = {
  "smbs",                               /* scheme */
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_ntlm_core_lm_resp`

```
  Curl_ntlm_core_mk_lm_hash(conn->passwd, lm_hash);
  Curl_ntlm_core_lm_resp(lm_hash, smbc->challenge, lm);
  Curl_ntlm_core_mk_nt_hash(conn->passwd, ...
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_ntlm_core_mk_lm_hash`

```

  Curl_ntlm_core_mk_lm_hash(conn->passwd, lm_hash);
  Curl_ntlm_core_lm_resp(lm_hash, smbc->challenge, lm);
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_ntlm_core_mk_nt_hash`

```
  Curl_ntlm_core_lm_resp(lm_hash, smbc->challenge, lm);
  Curl_ntlm_core_mk_nt_hash(conn->passwd, nt_hash);
  Curl_ntlm_core_lm_resp(nt_hash, smbc->ch...
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_pgrsSetDownloadSize`

```
      else {
        Curl_pgrsSetDownloadSize(data, data->req.size);
        if(data->set.get_filetime)
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```
    data->req.offset += len;
    Curl_pgrsSetUploadCounter(data, data->req.bytecount);
    if(data->req.bytecount >= data->req.size)
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_pgrsSetUploadSize`

```
      data->req.size = data->state.infilesize;
      Curl_pgrsSetUploadSize(data, data->req.size);
      next_state = SMB_UPLOAD;
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_read16_be`

```

  nbt_size = Curl_read16_be((const unsigned char *)
                            (buf + sizeof(unsigned short))) +
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_read16_le`

```
      msg_size += sizeof(unsigned short) +
        Curl_read16_le((const unsigned char *)&buf[msg_size]);
      if(nbt_size < msg_size)
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_safefree`

```
  (void) data;
  Curl_safefree(smbc->share);
  Curl_safefree(smbc->domain);
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_urldecode`

```
  /* URL decode the path */
  CURLcode result = Curl_urldecode(data->state.up.path, 0, &path, NULL,
                                   REJECT_CTRL);
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_xfer_recv`

```

  result = Curl_xfer_recv(data, buf + smbc->got, len, &bytes_read);
  if(result)
```

[↑ Back to docs](smb_c_docs.md)

### `Curl_xfer_send`

```

  result = Curl_xfer_send(data, smbc->send_buf, len, &bytes_written);
  if(result)
```

[↑ Back to docs](smb_c_docs.md)

### `calloc`

```
  /* Initialize the request state */
  data->req.p.smb = req = calloc(1, sizeof(struct smb_request));
  if(!req)
```

[↑ Back to docs](smb_c_docs.md)

### `capabilities`

```
  unsigned int session_key;
  unsigned int capabilities;
  unsigned int system_time_low;
```

[↑ Back to docs](smb_c_docs.md)

### `care`

```
  case SMB_CLOSE:
    /* We do not care if the close failed, proceed to tree disconnect anyway */
    next_state = SMB_TREE_DISCONNECT;
```

[↑ Back to docs](smb_c_docs.md)

### `case`

```
  switch(smbc->state) {
  case SMB_NEGOTIATE:
    if((smbc->got < sizeof(*nrsp) + sizeof(smbc->challenge) - 1) ||
```

[↑ Back to docs](smb_c_docs.md)

### `cfilters`

```
#include "multiif.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](smb_c_docs.md)

### `challenge`

```
  Curl_ntlm_core_mk_lm_hash(conn->passwd, lm_hash);
  Curl_ntlm_core_lm_resp(lm_hash, smbc->challenge, lm);
  Curl_ntlm_core_mk_nt_hash(conn->passwd, ...
```

[↑ Back to docs](smb_c_docs.md)

### `change`

```
  curl_off_t last_write_time;
  curl_off_t last_change_time;
  unsigned int ext_file_attributes;
```

[↑ Back to docs](smb_c_docs.md)

### `char`

```
struct smb_header {
  unsigned char nbt_type;
  unsigned char nbt_flags;
```

[↑ Back to docs](smb_c_docs.md)

### `chars`

```
  byte_count += strlen(smbc->user) + strlen(smbc->domain);
  byte_count += strlen(OS) + strlen(CLIENTNAME) + 4; /* 4 null chars */
  if(byte_count > s...
```

[↑ Back to docs](smb_c_docs.md)

### `check`

```
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,               ...
```

[↑ Back to docs](smb_c_docs.md)

### `close`

```

struct smb_close {
  unsigned char word_count;
```

[↑ Back to docs](smb_c_docs.md)

### `cmd`

```
static void smb_format_message(struct Curl_easy *data, struct smb_header *h,
                               unsigned char cmd, size_t len)
{
```

[↑ Back to docs](smb_c_docs.md)

### `com`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 *
```

[↑ Back to docs](smb_c_docs.md)

### `command`

```
  unsigned char magic[4];
  unsigned char command;
  unsigned int status;
```

[↑ Back to docs](smb_c_docs.md)

### `communicate`

```
  if(result && result != CURLE_AGAIN) {
    connclose(conn, "SMB: failed to communicate");
    return result;
```

[↑ Back to docs](smb_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "progress.h"
```

[↑ Back to docs](smb_c_docs.md)

### `conn_state`

```

static void conn_state(struct Curl_easy *data, enum smb_conn_state newstate)
{
```

[↑ Back to docs](smb_c_docs.md)

### `connclose`

```
    if(result) {
      connclose(conn, "SMB: failed to send negotiate message");
      return result;
```

[↑ Back to docs](smb_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "progress.h"
```

[↑ Back to docs](smb_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                            /* do_more */
  smb_connect,                          /* connect_it */
  smb_connection_state,                ...
```

[↑ Back to docs](smb_c_docs.md)

### `connectdata`

```
static CURLcode smb_setup_connection(struct Curl_easy *data,
                                     struct connectdata *conn);
static CURLcode smb_conne...
```

[↑ Back to docs](smb_c_docs.md)

### `connecting`

```
  smb_connect,                          /* connect_it */
  smb_connection_state,                 /* connecting */
  smb_request_state,                ...
```

[↑ Back to docs](smb_c_docs.md)

### `connection`

```
/* Local API functions */
static CURLcode smb_setup_connection(struct Curl_easy *data,
                                     struct connectdata *conn);
```

[↑ Back to docs](smb_c_docs.md)

### `connection_check`

```
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,               ...
```

[↑ Back to docs](smb_c_docs.md)

### `connkeep`

```
  /* Multiple requests are allowed with this connection */
  connkeep(conn, "SMB default");

```

[↑ Back to docs](smb_c_docs.md)

### `const`

```
 */
const struct Curl_handler Curl_handler_smb = {
  "smb",                                /* scheme */
```

[↑ Back to docs](smb_c_docs.md)

### `converting`

```

  /* Parse the path for the file path converting any forward slashes into
     backslashes */
```

[↑ Back to docs](smb_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](smb_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smb_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smb_c_docs.md)

### `count`

```
  struct smb_header h;
  unsigned char word_count;
  unsigned short dialect_index;
```

[↑ Back to docs](smb_c_docs.md)

### `create_disposition`

```
  unsigned int share_access;
  unsigned int create_disposition;
  unsigned int create_options;
```

[↑ Back to docs](smb_c_docs.md)

### `create_options`

```
  unsigned int create_disposition;
  unsigned int create_options;
  unsigned int impersonation_level;
```

[↑ Back to docs](smb_c_docs.md)

### `create_time`

```

  curl_off_t create_time;
  curl_off_t last_access_time;
```

[↑ Back to docs](smb_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smb_c_docs.md)

### `curl_endian`

```
#include "escape.h"
#include "curl_endian.h"

```

[↑ Back to docs](smb_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](smb_c_docs.md)

### `curl_ntlm_core`

```
#include "vtls/vtls.h"
#include "curl_ntlm_core.h"
#include "escape.h"
```

[↑ Back to docs](smb_c_docs.md)

### `curl_off_t`

```
  unsigned int access;
  curl_off_t allocation_size;
  unsigned int ext_file_attributes;
```

[↑ Back to docs](smb_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](smb_c_docs.md)

### `curl_socket_t`

```
static int smb_getsock(struct Curl_easy *data, struct connectdata *conn,
                       curl_socket_t *socks);
static CURLcode smb_parse_url_p...
```

[↑ Back to docs](smb_c_docs.md)


## D

### `DEBUGASSERT`

```
                     cmd, msg_len);
  DEBUGASSERT((sizeof(struct smb_header) + msg_len) <= MAX_MESSAGE_SIZE);
  memcpy(smbc->send_buf + sizeof(struct ...
```

[↑ Back to docs](smb_c_docs.md)

### `DEBUGBUILD`

```
  struct smb_conn *smbc = &data->conn->proto.smbc;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* For debug purposes */
```

[↑ Back to docs](smb_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
```

[↑ Back to docs](smb_c_docs.md)

### `Definitions`

```
/*
 * Definitions for SMB protocol data structures
 */
```

[↑ Back to docs](smb_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
```

[↑ Back to docs](smb_c_docs.md)

### `data`

```
#include "smb.h"
#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](smb_c_docs.md)

### `data_length`

```
  unsigned short pad;
  unsigned short data_length;
  unsigned short data_offset;
```

[↑ Back to docs](smb_c_docs.md)

### `data_offset`

```
  unsigned short data_length;
  unsigned short data_offset;
  unsigned int offset_high;
```

[↑ Back to docs](smb_c_docs.md)

### `dead`

```
static CURLcode smb_disconnect(struct Curl_easy *data,
                               struct connectdata *conn, bool dead);
static int smb_getsock(str...
```

[↑ Back to docs](smb_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](smb_c_docs.md)

### `decode`

```

  /* URL decode the path */
  CURLcode result = Curl_urldecode(data->state.up.path, 0, &path, NULL,
```

[↑ Back to docs](smb_c_docs.md)

### `default`

```
  /* Multiple requests are allowed with this connection */
  connkeep(conn, "SMB default");

```

[↑ Back to docs](smb_c_docs.md)

### `define`

```

#if !defined(CURL_DISABLE_SMB) && defined(USE_CURL_NTLM_CORE)

```

[↑ Back to docs](smb_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_SMB) && defined(USE_CURL_NTLM_CORE)

```

[↑ Back to docs](smb_c_docs.md)

### `defport`

```
  ZERO_NULL,                            /* attach connection */
  PORT_SMB,                             /* defport */
  CURLPROTO_SMB,                ...
```

[↑ Back to docs](smb_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_c_docs.md)

### `dialect_index`

```
  unsigned char word_count;
  unsigned short dialect_index;
  unsigned char security_mode;
```

[↑ Back to docs](smb_c_docs.md)

### `different`

```
  unsigned short tid; /* Even if we connect to the same tree as another */
  unsigned short fid; /* request, the tid will be different */
  CURLcode r...
```

[↑ Back to docs](smb_c_docs.md)

### `disconnect`

```

struct smb_tree_disconnect {
  unsigned char word_count;
```

[↑ Back to docs](smb_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smb_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_c_docs.md)

### `do_it`

```
  smb_setup_connection,                 /* setup_connection */
  smb_do,                               /* do_it */
  ZERO_NULL,                       ...
```

[↑ Back to docs](smb_c_docs.md)

### `do_more`

```
  ZERO_NULL,                            /* done */
  ZERO_NULL,                            /* do_more */
  smb_connect,                          /* co...
```

[↑ Back to docs](smb_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smb_c_docs.md)

### `doing`

```
  smb_connection_state,                 /* connecting */
  smb_request_state,                    /* doing */
  smb_getsock,                          /...
```

[↑ Back to docs](smb_c_docs.md)

### `doing_getsock`

```
  smb_getsock,                          /* proto_getsock */
  smb_getsock,                          /* doing_getsock */
  ZERO_NULL,                  ...
```

[↑ Back to docs](smb_c_docs.md)

### `domain`

```

  /* Parse the username, domain, and password */
  slash = strchr(conn->user, '/');
```

[↑ Back to docs](smb_c_docs.md)

### `domore_getsock`

```
  smb_getsock,                          /* doing_getsock */
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                 ...
```

[↑ Back to docs](smb_c_docs.md)

### `done`

```
                                     struct connectdata *conn);
static CURLcode smb_connect(struct Curl_easy *data, bool *done);
static CURLcode smb_c...
```

[↑ Back to docs](smb_c_docs.md)


## E

### `Even`

```
  char *path;
  unsigned short tid; /* Even if we connect to the same tree as another */
  unsigned short fid; /* request, the tid will be different *...
```

[↑ Back to docs](smb_c_docs.md)

### `Exacq`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 *
```

[↑ Back to docs](smb_c_docs.md)

### `early`

```
  CURLcode result;
  *msg = NULL; /* if it returns early */

```

[↑ Back to docs](smb_c_docs.md)

### `easy`

```
/* Local API functions */
static CURLcode smb_setup_connection(struct Curl_easy *data,
                                     struct connectdata *conn);
```

[↑ Back to docs](smb_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](smb_c_docs.md)

### `elif`

```
#  pragma pack(1)
#elif defined(__GNUC__)
#  define PACK __attribute__((packed))
```

[↑ Back to docs](smb_c_docs.md)

### `else`

```
#  define PACK __attribute__((packed))
#else
#  define PACK
```

[↑ Back to docs](smb_c_docs.md)

### `encryption_key_length`

```
  unsigned short server_time_zone;
  unsigned char encryption_key_length;
  unsigned short byte_count;
```

[↑ Back to docs](smb_c_docs.md)

### `end_of_file`

```
  curl_off_t allocation_size;
  curl_off_t end_of_file;
} PACK;
```

[↑ Back to docs](smb_c_docs.md)

### `endian`

```
#include "escape.h"
#include "curl_endian.h"

```

[↑ Back to docs](smb_c_docs.md)

### `endif`

```
#define getpid GetCurrentProcessId
#endif

```

[↑ Back to docs](smb_c_docs.md)

### `enum`

```
/* SMB request state */
enum smb_req_state {
  SMB_REQUESTING,
```

[↑ Back to docs](smb_c_docs.md)

### `eos`

```
      (size_t)MAX_MESSAGE_SIZE : smbc->upload_size;
    bool eos;

```

[↑ Back to docs](smb_c_docs.md)

### `escape`

```
#include "curl_ntlm_core.h"
#include "escape.h"
#include "curl_endian.h"
```

[↑ Back to docs](smb_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](smb_c_docs.md)

### `ext_file_attributes`

```
  curl_off_t allocation_size;
  unsigned int ext_file_attributes;
  unsigned int share_access;
```

[↑ Back to docs](smb_c_docs.md)


## F

### `FALSE`

```
    if((conn->handler->flags & PROTOPT_SSL)) {
      bool ssl_done = FALSE;
      result = Curl_conn_connect(data, FIRSTSOCKET, FALSE, &ssl_done);
```

[↑ Back to docs](smb_c_docs.md)

### `FIRSTSOCKET`

```
      bool ssl_done = FALSE;
      result = Curl_conn_connect(data, FIRSTSOCKET, FALSE, &ssl_done);
      if(result && result != CURLE_AGAIN)
```

[↑ Back to docs](smb_c_docs.md)

### `For`

```
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* For debug purposes */
  static const char * const names[] = {
```

[↑ Back to docs](smb_c_docs.md)

### `failed`

```
    if(result) {
      connclose(conn, "SMB: failed to send negotiate message");
      return result;
```

[↑ Back to docs](smb_c_docs.md)

### `failf`

```
  if(data->state.upload && (data->state.infilesize < 0)) {
    failf(data, "SMB upload needs to know the size up front");
    return CURLE_SEND_ERROR;
```

[↑ Back to docs](smb_c_docs.md)

### `family`

```
  CURLPROTO_SMB,                        /* protocol */
  CURLPROTO_SMB,                        /* family */
  PROTOPT_NONE                          /*...
```

[↑ Back to docs](smb_c_docs.md)

### `fid`

```
  unsigned int flags;
  unsigned int root_fid;
  unsigned int access;
```

[↑ Back to docs](smb_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](smb_c_docs.md)

### `filetime`

```
        Curl_pgrsSetDownloadSize(data, data->req.size);
        if(data->set.get_filetime)
          get_posix_time(&data->info.filetime, smb_m->last_...
```

[↑ Back to docs](smb_c_docs.md)

### `fit`

```
 * Convert a timestamp from the Windows world (100 nsec units from 1 Jan 1601)
 * to Posix time. Cap the output to fit within a time_t.
 */
```

[↑ Back to docs](smb_c_docs.md)

### `flags`

```
  unsigned char nbt_type;
  unsigned char nbt_flags;
  unsigned short nbt_length;
```

[↑ Back to docs](smb_c_docs.md)

### `flags2`

```
  unsigned char flags;
  unsigned short flags2;
  unsigned short pid_high;
```

[↑ Back to docs](smb_c_docs.md)

### `for`

```
/*
 * Definitions for SMB protocol data structures
 */
```

[↑ Back to docs](smb_c_docs.md)

### `forward`

```

  /* Parse the path for the file path converting any forward slashes into
     backslashes */
```

[↑ Back to docs](smb_c_docs.md)

### `free`

```
  (void) data;
  Curl_safefree(smbc->share);
  Curl_safefree(smbc->domain);
```

[↑ Back to docs](smb_c_docs.md)

### `from`

```
  if(smbc->state != newstate)
    infof(data, "SMB conn %p state change from %s to %s",
          (void *)smbc, names[smbc->state], names[newstate]);
```

[↑ Back to docs](smb_c_docs.md)

### `front`

```
  if(data->state.upload && (data->state.infilesize < 0)) {
    failf(data, "SMB upload needs to know the size up front");
    return CURLE_SEND_ERROR;
```

[↑ Back to docs](smb_c_docs.md)

### `functions`

```

/* Local API functions */
static CURLcode smb_setup_connection(struct Curl_easy *data,
```

[↑ Back to docs](smb_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](smb_c_docs.md)


## G

### `GETSOCK_READSOCK`

```
  socks[0] = conn->sock[FIRSTSOCKET];
  return GETSOCK_READSOCK(0) | GETSOCK_WRITESOCK(0);
}
```

[↑ Back to docs](smb_c_docs.md)

### `GETSOCK_WRITESOCK`

```
  socks[0] = conn->sock[FIRSTSOCKET];
  return GETSOCK_READSOCK(0) | GETSOCK_WRITESOCK(0);
}
```

[↑ Back to docs](smb_c_docs.md)

### `GetCurrentProcessId`

```
#ifdef _WIN32
#define getpid GetCurrentProcessId
#endif
```

[↑ Back to docs](smb_c_docs.md)

### `get_filetime`

```
        Curl_pgrsSetDownloadSize(data, data->req.size);
        if(data->set.get_filetime)
          get_posix_time(&data->info.filetime, smb_m->last_...
```

[↑ Back to docs](smb_c_docs.md)

### `get_posix_time`

```
 */
static void get_posix_time(time_t *out, curl_off_t timestamp)
{
```

[↑ Back to docs](smb_c_docs.md)

### `getpid`

```
#ifdef _WIN32
#define getpid GetCurrentProcessId
#endif
```

[↑ Back to docs](smb_c_docs.md)

### `got`

```

struct smb_negotiate_response {
  struct smb_header h;
```

[↑ Back to docs](smb_c_docs.md)


## H

### `handle`

```
/*
 * SMB handler interface
 */
```

[↑ Back to docs](smb_c_docs.md)

### `handler`

```
/*
 * SMB handler interface
 */
```

[↑ Back to docs](smb_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
```

[↑ Back to docs](smb_c_docs.md)

### `header`

```

struct smb_header {
  unsigned char nbt_type;
```

[↑ Back to docs](smb_c_docs.md)

### `host`

```
    smbc->user = conn->user;
    smbc->domain = strdup(conn->host.name);
    if(!smbc->domain)
```

[↑ Back to docs](smb_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smb_c_docs.md)

### `htons`

```
  memset(h, 0, sizeof(*h));
  h->nbt_length = htons((unsigned short) (sizeof(*h) - sizeof(unsigned int) +
                                          le...
```

[↑ Back to docs](smb_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](smb_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](smb_c_docs.md)

### `Initialize`

```

  /* Initialize the request state */
  data->req.p.smb = req = calloc(1, sizeof(struct smb_request));
```

[↑ Back to docs](smb_c_docs.md)

### `Invalid`

```
      if(off + sizeof(unsigned int) + len > smbc->got) {
        failf(data, "Invalid input packet");
        result = CURLE_RECV_ERROR;
```

[↑ Back to docs](smb_c_docs.md)

### `ifdef`

```

#ifdef _WIN32
#define getpid GetCurrentProcessId
```

[↑ Back to docs](smb_c_docs.md)

### `ignore`

```
    smb_pop_message(conn);
    return CURLE_OK; /* ignore */
  }
```

[↑ Back to docs](smb_c_docs.md)

### `impersonation_level`

```
  unsigned int create_options;
  unsigned int impersonation_level;
  unsigned char security_flags;
```

[↑ Back to docs](smb_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](smb_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](smb_c_docs.md)

### `infilesize`

```

  if(data->state.upload && (data->state.infilesize < 0)) {
    failf(data, "SMB upload needs to know the size up front");
```

[↑ Back to docs](smb_c_docs.md)

### `info`

```
  if(smbc->state != newstate)
    infof(data, "SMB conn %p state change from %s to %s",
          (void *)smbc, names[smbc->state], names[newstate]);
```

[↑ Back to docs](smb_c_docs.md)

### `infof`

```
  if(smbc->state != newstate)
    infof(data, "SMB conn %p state change from %s to %s",
          (void *)smbc, names[smbc->state], names[newstate]);
```

[↑ Back to docs](smb_c_docs.md)

### `input`

```
      if(off + sizeof(unsigned int) + len > smbc->got) {
        failf(data, "Invalid input packet");
        result = CURLE_RECV_ERROR;
```

[↑ Back to docs](smb_c_docs.md)

### `int`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 *
```

[↑ Back to docs](smb_c_docs.md)

### `interface`

```
/*
 * SMB handler interface
 */
```

[↑ Back to docs](smb_c_docs.md)

### `into`

```

  /* Parse the path for the file path converting any forward slashes into
     backslashes */
```

[↑ Back to docs](smb_c_docs.md)


## J

### `Jan`

```
/*
 * Convert a timestamp from the Windows world (100 nsec units from 1 Jan 1601)
 * to Posix time. Cap the output to fit within a time_t.
```

[↑ Back to docs](smb_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](smb_c_docs.md)

### `know`

```
  if(data->state.upload && (data->state.infilesize < 0)) {
    failf(data, "SMB upload needs to know the size up front");
    return CURLE_SEND_ERROR;
```

[↑ Back to docs](smb_c_docs.md)


## L

### `LAST`

```
    "SMB_CONNECTED",
    /* LAST */
  };
```

[↑ Back to docs](smb_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](smb_c_docs.md)

### `Local`

```

/* Local API functions */
static CURLcode smb_setup_connection(struct Curl_easy *data,
```

[↑ Back to docs](smb_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](smb_c_docs.md)

### `last_access_time`

```
  curl_off_t create_time;
  curl_off_t last_access_time;
  curl_off_t last_write_time;
```

[↑ Back to docs](smb_c_docs.md)

### `last_change_time`

```
  curl_off_t last_write_time;
  curl_off_t last_change_time;
  unsigned int ext_file_attributes;
```

[↑ Back to docs](smb_c_docs.md)

### `last_mtime`

```
  unsigned short fid;
  unsigned int last_mtime;
  unsigned short byte_count;
```

[↑ Back to docs](smb_c_docs.md)

### `last_write_time`

```
  curl_off_t last_access_time;
  curl_off_t last_write_time;
  curl_off_t last_change_time;
```

[↑ Back to docs](smb_c_docs.md)

### `len`

```
  unsigned char nbt_flags;
  unsigned short nbt_length;
  unsigned char magic[4];
```

[↑ Back to docs](smb_c_docs.md)

### `lengths`

```
  unsigned int session_key;
  unsigned short lengths[2];
  unsigned int pad;
```

[↑ Back to docs](smb_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_c_docs.md)

### `little`

```

/* SMB is mostly little endian */
#if (defined(__BYTE_ORDER__) && __BYTE_ORDER__ == __ORDER_BIG_ENDIAN__) || \
```

[↑ Back to docs](smb_c_docs.md)

### `lm_hash`

```
  char *p = msg.bytes;
  unsigned char lm_hash[21];
  unsigned char lm[24];
```

[↑ Back to docs](smb_c_docs.md)


## M

### `MAX_MESSAGE_SIZE`

```
#define MAX_PAYLOAD_SIZE  0x8000
#define MAX_MESSAGE_SIZE  (MAX_PAYLOAD_SIZE + 0x1000)
#define CLIENTNAME        "curl"
```

[↑ Back to docs](smb_c_docs.md)

### `MAX_PAYLOAD_SIZE`

```

#define MAX_PAYLOAD_SIZE  0x8000
#define MAX_MESSAGE_SIZE  (MAX_PAYLOAD_SIZE + 0x1000)
```

[↑ Back to docs](smb_c_docs.md)

### `MSGCAT`

```
/* Append a string to an SMB message */
#define MSGCAT(str)                             \
  do {                                          \
```

[↑ Back to docs](smb_c_docs.md)

### `MSGCATNULL`

```
/* Append a null-terminated string to an SMB message */
#define MSGCATNULL(str)                         \
  do {                                      ...
```

[↑ Back to docs](smb_c_docs.md)

### `Match`

```
  MSGCATNULL(smbc->share);
  MSGCATNULL(SERVICENAME); /* Match any type of service */
  byte_count = p - msg.bytes;
```

[↑ Back to docs](smb_c_docs.md)

### `Multiple`

```

  /* Multiple requests are allowed with this connection */
  connkeep(conn, "SMB default");
```

[↑ Back to docs](smb_c_docs.md)

### `magic`

```
  unsigned short nbt_length;
  unsigned char magic[4];
  unsigned char command;
```

[↑ Back to docs](smb_c_docs.md)

### `malloc`

```
  smbc->state = SMB_CONNECTING;
  smbc->recv_buf = malloc(MAX_MESSAGE_SIZE);
  if(!smbc->recv_buf)
```

[↑ Back to docs](smb_c_docs.md)

### `max_buffer_size`

```
  unsigned short max_number_vcs;
  unsigned int max_buffer_size;
  unsigned int max_raw_size;
```

[↑ Back to docs](smb_c_docs.md)

### `max_bytes`

```
  unsigned int offset;
  unsigned short max_bytes;
  unsigned short min_bytes;
```

[↑ Back to docs](smb_c_docs.md)

### `max_mpx_count`

```
  unsigned char security_mode;
  unsigned short max_mpx_count;
  unsigned short max_number_vcs;
```

[↑ Back to docs](smb_c_docs.md)

### `max_number_vcs`

```
  unsigned short max_mpx_count;
  unsigned short max_number_vcs;
  unsigned int max_buffer_size;
```

[↑ Back to docs](smb_c_docs.md)

### `max_raw_size`

```
  unsigned int max_buffer_size;
  unsigned int max_raw_size;
  unsigned int session_key;
```

[↑ Back to docs](smb_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_c_docs.md)

### `memcpy`

```
                                          len));
  memcpy((char *)h->magic, "\xffSMB", 4);
  h->command = cmd;
```

[↑ Back to docs](smb_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](smb_c_docs.md)

### `memset`

```

  memset(h, 0, sizeof(*h));
  h->nbt_length = htons((unsigned short) (sizeof(*h) - sizeof(unsigned int) +
```

[↑ Back to docs](smb_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_c_docs.md)

### `message`

```

/* Append a string to an SMB message */
#define MSGCAT(str)                             \
```

[↑ Back to docs](smb_c_docs.md)

### `mid`

```
  unsigned short uid;
  unsigned short mid;
} PACK;
```

[↑ Back to docs](smb_c_docs.md)

### `min_bytes`

```
  unsigned short max_bytes;
  unsigned short min_bytes;
  unsigned int timeout;
```

[↑ Back to docs](smb_c_docs.md)

### `missing`

```
    Curl_safefree(smbc->share);
    failf(data, "missing share in URL path for SMB");
    return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](smb_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_c_docs.md)

### `mostly`

```

/* SMB is mostly little endian */
#if (defined(__BYTE_ORDER__) && __BYTE_ORDER__ == __ORDER_BIG_ENDIAN__) || \
```

[↑ Back to docs](smb_c_docs.md)

### `msg`

```

static CURLcode smb_recv_message(struct Curl_easy *data, void **msg)
{
```

[↑ Back to docs](smb_c_docs.md)

### `msg_len`

```
static CURLcode smb_send_message(struct Curl_easy *data, unsigned char cmd,
                                 const void *msg, size_t msg_len)
{
```

[↑ Back to docs](smb_c_docs.md)

### `msg_size`

```
  size_t nbt_size;
  size_t msg_size;
  size_t len = MAX_MESSAGE_SIZE - smbc->got;
```

[↑ Back to docs](smb_c_docs.md)

### `multiif`

```
#include "sendf.h"
#include "multiif.h"
#include "cfilters.h"
```

[↑ Back to docs](smb_c_docs.md)

### `must`

```

  /* The share must be present */
  if(!slash) {
```

[↑ Back to docs](smb_c_docs.md)


## N

### `NULL`

```
  smb_do,                               /* do_it */
  ZERO_NULL,                            /* done */
  ZERO_NULL,                            /* do_m...
```

[↑ Back to docs](smb_c_docs.md)

### `Nagel`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 *
```

[↑ Back to docs](smb_c_docs.md)

### `name`

```
  unsigned char pad;
  unsigned short name_length;
  unsigned int flags;
```

[↑ Back to docs](smb_c_docs.md)

### `name_length`

```
  unsigned char pad;
  unsigned short name_length;
  unsigned int flags;
```

[↑ Back to docs](smb_c_docs.md)

### `names`

```
  /* For debug purposes */
  static const char * const names[] = {
    "SMB_NOT_CONNECTED",
```

[↑ Back to docs](smb_c_docs.md)

### `nbt`

```
struct smb_header {
  unsigned char nbt_type;
  unsigned char nbt_flags;
```

[↑ Back to docs](smb_c_docs.md)

### `nbt_flags`

```
  unsigned char nbt_type;
  unsigned char nbt_flags;
  unsigned short nbt_length;
```

[↑ Back to docs](smb_c_docs.md)

### `nbt_length`

```
  unsigned char nbt_flags;
  unsigned short nbt_length;
  unsigned char magic[4];
```

[↑ Back to docs](smb_c_docs.md)

### `nbt_size`

```
  ssize_t bytes_read;
  size_t nbt_size;
  size_t msg_size;
```

[↑ Back to docs](smb_c_docs.md)

### `nbt_type`

```
struct smb_header {
  unsigned char nbt_type;
  unsigned char nbt_flags;
```

[↑ Back to docs](smb_c_docs.md)

### `needs`

```
  if(data->state.upload && (data->state.infilesize < 0)) {
    failf(data, "SMB upload needs to know the size up front");
    return CURLE_SEND_ERROR;
```

[↑ Back to docs](smb_c_docs.md)

### `negotiate`

```

struct smb_negotiate_response {
  struct smb_header h;
```

[↑ Back to docs](smb_c_docs.md)

### `negotiation`

```
       h->status) {
      connclose(conn, "SMB: negotiation failed");
      return CURLE_COULDNT_CONNECT;
```

[↑ Back to docs](smb_c_docs.md)

### `newstate`

```

static void conn_state(struct Curl_easy *data, enum smb_conn_state newstate)
{
```

[↑ Back to docs](smb_c_docs.md)

### `next_state`

```
  struct smb_conn *smbc = &conn->proto.smbc;
  enum smb_req_state next_state = SMB_DONE;
  unsigned short len;
```

[↑ Back to docs](smb_c_docs.md)

### `not`

```
  char *path;
  unsigned short tid; /* Even if we connect to the same tree as another */
  unsigned short fid; /* request, the tid will be different *...
```

[↑ Back to docs](smb_c_docs.md)

### `nread`

```
  if(!smbc->send_size && smbc->upload_size) {
    size_t nread = smbc->upload_size > (size_t)MAX_MESSAGE_SIZE ?
      (size_t)MAX_MESSAGE_SIZE : smbc-...
```

[↑ Back to docs](smb_c_docs.md)

### `nrsp`

```
  struct smb_conn *smbc = &conn->proto.smbc;
  struct smb_negotiate_response *nrsp;
  struct smb_header *h;
```

[↑ Back to docs](smb_c_docs.md)

### `nsec`

```
/*
 * Convert a timestamp from the Windows world (100 nsec units from 1 Jan 1601)
 * to Posix time. Cap the output to fit within a time_t.
```

[↑ Back to docs](smb_c_docs.md)

### `nt_hash`

```
  unsigned char lm[24];
  unsigned char nt_hash[21];
  unsigned char nt[24];
```

[↑ Back to docs](smb_c_docs.md)

### `null`

```

/* Append a null-terminated string to an SMB message */
#define MSGCATNULL(str)                         \
```

[↑ Back to docs](smb_c_docs.md)

### `nulls`

```
  size_t byte_count = strlen(conn->host.name) + strlen(smbc->share);
  byte_count += strlen(SERVICENAME) + 5; /* 2 nulls and 3 backslashes */
  if(byt...
```

[↑ Back to docs](smb_c_docs.md)


## O

### `off`

```
  unsigned char pad;
  unsigned short offset;
} PACK;
```

[↑ Back to docs](smb_c_docs.md)

### `offset`

```
  unsigned char pad;
  unsigned short offset;
} PACK;
```

[↑ Back to docs](smb_c_docs.md)

### `offset_high`

```
  unsigned short remaining;
  unsigned int offset_high;
  unsigned short byte_count;
```

[↑ Back to docs](smb_c_docs.md)

### `one`

```
  unsigned int system_time_high;
  unsigned short server_time_zone;
  unsigned char encryption_key_length;
```

[↑ Back to docs](smb_c_docs.md)

### `op_lock_level`

```
  struct andx andx;
  unsigned char op_lock_level;
  unsigned short fid;
```

[↑ Back to docs](smb_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_c_docs.md)

### `out`

```
  unsigned short min_bytes;
  unsigned int timeout;
  unsigned short remaining;
```

[↑ Back to docs](smb_c_docs.md)

### `output`

```
 * Convert a timestamp from the Windows world (100 nsec units from 1 Jan 1601)
 * to Posix time. Cap the output to fit within a time_t.
 */
```

[↑ Back to docs](smb_c_docs.md)


## P

### `PACK`

```
#if defined(_MSC_VER) || defined(__ILEC400__)
#  define PACK
#  pragma pack(push)
```

[↑ Back to docs](smb_c_docs.md)

### `PORT_SMB`

```
  ZERO_NULL,                            /* attach connection */
  PORT_SMB,                             /* defport */
  CURLPROTO_SMB,                ...
```

[↑ Back to docs](smb_c_docs.md)

### `PORT_SMBS`

```
  ZERO_NULL,                            /* attach connection */
  PORT_SMBS,                            /* defport */
  CURLPROTO_SMBS,               ...
```

[↑ Back to docs](smb_c_docs.md)

### `PROTOPT_NONE`

```
  CURLPROTO_SMB,                        /* family */
  PROTOPT_NONE                          /* flags */
};
```

[↑ Back to docs](smb_c_docs.md)

### `PROTOPT_SSL`

```
  CURLPROTO_SMB,                        /* family */
  PROTOPT_SSL                           /* flags */
};
```

[↑ Back to docs](smb_c_docs.md)

### `Parse`

```

  /* Parse the URL path */
  return smb_parse_url_path(data, conn);
```

[↑ Back to docs](smb_c_docs.md)

### `Posix`

```
 * Convert a timestamp from the Windows world (100 nsec units from 1 Jan 1601)
 * to Posix time. Cap the output to fit within a time_t.
 */
```

[↑ Back to docs](smb_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](smb_c_docs.md)

### `pack`

```
#  define PACK
#  pragma pack(push)
#  pragma pack(1)
```

[↑ Back to docs](smb_c_docs.md)

### `packed`

```
#elif defined(__GNUC__)
#  define PACK __attribute__((packed))
#else
```

[↑ Back to docs](smb_c_docs.md)

### `packet`

```
      if(off + sizeof(unsigned int) + len > smbc->got) {
        failf(data, "Invalid input packet");
        result = CURLE_RECV_ERROR;
```

[↑ Back to docs](smb_c_docs.md)

### `pad`

```
  unsigned char signature[8];
  unsigned short pad;
  unsigned short tid;
```

[↑ Back to docs](smb_c_docs.md)

### `pad2`

```
  unsigned short byte_count;
  unsigned char pad2;
} PACK;
```

[↑ Back to docs](smb_c_docs.md)

### `padding`

```
  msg = (struct smb_write *)smbc->send_buf;
  if(upload_size >= MAX_PAYLOAD_SIZE - 1) /* There is one byte of padding */
    upload_size = MAX_PAYLOAD...
```

[↑ Back to docs](smb_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_c_docs.md)

### `passwd`

```

  Curl_ntlm_core_mk_lm_hash(conn->passwd, lm_hash);
  Curl_ntlm_core_lm_resp(lm_hash, smbc->challenge, lm);
```

[↑ Back to docs](smb_c_docs.md)

### `password`

```

  /* Check we have a username and password to authenticate with */
  if(!data->state.aptr.user)
```

[↑ Back to docs](smb_c_docs.md)

### `path`

```
                       curl_socket_t *socks);
static CURLcode smb_parse_url_path(struct Curl_easy *data,
                                   struct con...
```

[↑ Back to docs](smb_c_docs.md)

### `perform_getsock`

```
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                            /* perform_getsock */
  smb_disconnect,          ...
```

[↑ Back to docs](smb_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](smb_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](smb_c_docs.md)

### `pid`

```
#ifdef _WIN32
#define getpid GetCurrentProcessId
#endif
```

[↑ Back to docs](smb_c_docs.md)

### `pid_high`

```
  unsigned short flags2;
  unsigned short pid_high;
  unsigned char signature[8];
```

[↑ Back to docs](smb_c_docs.md)

### `pop`

```
#if defined(_MSC_VER) || defined(__ILEC400__)
#  pragma pack(pop)
#endif
```

[↑ Back to docs](smb_c_docs.md)

### `pragma`

```
#  define PACK
#  pragma pack(push)
#  pragma pack(1)
```

[↑ Back to docs](smb_c_docs.md)

### `present`

```

  /* The share must be present */
  if(!slash) {
```

[↑ Back to docs](smb_c_docs.md)

### `previous`

```

  /* Send the previous message and check for a response */
  result = smb_send_and_recv(data, &msg);
```

[↑ Back to docs](smb_c_docs.md)

### `proceed`

```
  case SMB_CLOSE:
    /* We do not care if the close failed, proceed to tree disconnect anyway */
    next_state = SMB_TREE_DISCONNECT;
```

[↑ Back to docs](smb_c_docs.md)

### `progress`

```
#include "connect.h"
#include "progress.h"
#include "transfer.h"
```

[↑ Back to docs](smb_c_docs.md)

### `proto`

```
/*
 * Definitions for SMB protocol data structures
 */
```

[↑ Back to docs](smb_c_docs.md)

### `proto_getsock`

```
  smb_request_state,                    /* doing */
  smb_getsock,                          /* proto_getsock */
  smb_getsock,                        ...
```

[↑ Back to docs](smb_c_docs.md)

### `protocol`

```
/*
 * Definitions for SMB protocol data structures
 */
```

[↑ Back to docs](smb_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_c_docs.md)

### `purposes`

```
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* For debug purposes */
  static const char * const names[] = {
```

[↑ Back to docs](smb_c_docs.md)

### `push`

```
#  define PACK
#  pragma pack(push)
#  pragma pack(1)
```

[↑ Back to docs](smb_c_docs.md)

### `pw_len`

```
  unsigned short flags;
  unsigned short pw_len;
  unsigned short byte_count;
```

[↑ Back to docs](smb_c_docs.md)


## R

### `REJECT_CTRL`

```
  CURLcode result = Curl_urldecode(data->state.up.path, 0, &path, NULL,
                                   REJECT_CTRL);
  if(result)
```

[↑ Back to docs](smb_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_c_docs.md)

### `recv_buf`

```
  smbc->state = SMB_CONNECTING;
  smbc->recv_buf = malloc(MAX_MESSAGE_SIZE);
  if(!smbc->recv_buf)
```

[↑ Back to docs](smb_c_docs.md)

### `remaining`

```
  unsigned int timeout;
  unsigned short remaining;
  unsigned int offset_high;
```

[↑ Back to docs](smb_c_docs.md)

### `req`

```
static CURLcode smb_do(struct Curl_easy *data, bool *done);
static CURLcode smb_request_state(struct Curl_easy *data, bool *done);
static CURLcode smb...
```

[↑ Back to docs](smb_c_docs.md)

### `request`

```
static CURLcode smb_do(struct Curl_easy *data, bool *done);
static CURLcode smb_request_state(struct Curl_easy *data, bool *done);
static CURLcode smb...
```

[↑ Back to docs](smb_c_docs.md)

### `request_state`

```
static CURLcode smb_do(struct Curl_easy *data, bool *done);
static CURLcode smb_request_state(struct Curl_easy *data, bool *done);
static CURLcode smb...
```

[↑ Back to docs](smb_c_docs.md)

### `requests`

```

  /* Multiple requests are allowed with this connection */
  connkeep(conn, "SMB default");
```

[↑ Back to docs](smb_c_docs.md)

### `response`

```

struct smb_negotiate_response {
  struct smb_header h;
```

[↑ Back to docs](smb_c_docs.md)

### `result`

```
  unsigned short fid; /* request, the tid will be different */
  CURLcode result;
};
```

[↑ Back to docs](smb_c_docs.md)

### `return`

```
{
  return (unsigned short) ((x << 8) | ((x >> 8) & 0xff));
}
```

[↑ Back to docs](smb_c_docs.md)

### `returns`

```
  CURLcode result;
  *msg = NULL; /* if it returns early */

```

[↑ Back to docs](smb_c_docs.md)

### `root_fid`

```
  unsigned int flags;
  unsigned int root_fid;
  unsigned int access;
```

[↑ Back to docs](smb_c_docs.md)


## S

### `SERVICENAME`

```
#define CLIENTNAME        "curl"
#define SERVICENAME       "?????"

```

[↑ Back to docs](smb_c_docs.md)

### `SIZEOF_CURL_OFF_T`

```
  timestamp /= 10000000;
#if SIZEOF_TIME_T < SIZEOF_CURL_OFF_T
  if(timestamp > TIME_T_MAX)
```

[↑ Back to docs](smb_c_docs.md)

### `SIZEOF_TIME_T`

```
  timestamp /= 10000000;
#if SIZEOF_TIME_T < SIZEOF_CURL_OFF_T
  if(timestamp > TIME_T_MAX)
```

[↑ Back to docs](smb_c_docs.md)

### `SMB`

```

#if !defined(CURL_DISABLE_SMB) && defined(USE_CURL_NTLM_CORE)

```

[↑ Back to docs](smb_c_docs.md)

### `SMBS`

```
/*
 * SMBS handler interface
 */
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_CAP_LARGE_FILES`

```

#define SMB_CAP_LARGE_FILES           0x08
#define SMB_GENERIC_WRITE             0x40000000
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_CLOSE`

```
  SMB_UPLOAD,
  SMB_CLOSE,
  SMB_TREE_DISCONNECT,
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_COM_CLOSE`

```

#define SMB_COM_CLOSE                 0x04
#define SMB_COM_READ_ANDX             0x2e
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_COM_NEGOTIATE`

```
#define SMB_COM_TREE_DISCONNECT       0x71
#define SMB_COM_NEGOTIATE             0x72
#define SMB_COM_SETUP_ANDX            0x73
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_COM_NO_ANDX_COMMAND`

```
#define SMB_COM_NT_CREATE_ANDX        0xa2
#define SMB_COM_NO_ANDX_COMMAND       0xff

```

[↑ Back to docs](smb_c_docs.md)

### `SMB_COM_NT_CREATE_ANDX`

```
#define SMB_COM_TREE_CONNECT_ANDX     0x75
#define SMB_COM_NT_CREATE_ANDX        0xa2
#define SMB_COM_NO_ANDX_COMMAND       0xff
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_COM_READ_ANDX`

```
#define SMB_COM_CLOSE                 0x04
#define SMB_COM_READ_ANDX             0x2e
#define SMB_COM_WRITE_ANDX            0x2f
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_COM_SETUP_ANDX`

```
#define SMB_COM_NEGOTIATE             0x72
#define SMB_COM_SETUP_ANDX            0x73
#define SMB_COM_TREE_CONNECT_ANDX     0x75
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_COM_TREE_CONNECT_ANDX`

```
#define SMB_COM_SETUP_ANDX            0x73
#define SMB_COM_TREE_CONNECT_ANDX     0x75
#define SMB_COM_NT_CREATE_ANDX        0xa2
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_COM_TREE_DISCONNECT`

```
#define SMB_COM_WRITE_ANDX            0x2f
#define SMB_COM_TREE_DISCONNECT       0x71
#define SMB_COM_NEGOTIATE             0x72
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_COM_WRITE_ANDX`

```
#define SMB_COM_READ_ANDX             0x2e
#define SMB_COM_WRITE_ANDX            0x2f
#define SMB_COM_TREE_DISCONNECT       0x71
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_CONNECTED`

```
    "SMB_SETUP",
    "SMB_CONNECTED",
    /* LAST */
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_CONNECTING`

```
    "SMB_NOT_CONNECTED",
    "SMB_CONNECTING",
    "SMB_NEGOTIATE",
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_DONE`

```
  SMB_TREE_DISCONNECT,
  SMB_DONE
};
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_DOWNLOAD`

```
  SMB_OPEN,
  SMB_DOWNLOAD,
  SMB_UPLOAD,
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_ERR_NOACCESS`

```

#define SMB_ERR_NOACCESS              0x00050001

```

[↑ Back to docs](smb_c_docs.md)

### `SMB_FILE_OPEN`

```
#define SMB_FILE_SHARE_ALL            0x07
#define SMB_FILE_OPEN                 0x01
#define SMB_FILE_OVERWRITE_IF         0x05
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_FILE_OVERWRITE_IF`

```
#define SMB_FILE_OPEN                 0x01
#define SMB_FILE_OVERWRITE_IF         0x05

```

[↑ Back to docs](smb_c_docs.md)

### `SMB_FILE_SHARE_ALL`

```
#define SMB_GENERIC_READ              0x80000000
#define SMB_FILE_SHARE_ALL            0x07
#define SMB_FILE_OPEN                 0x01
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_FLAGS2_IS_LONG_NAME`

```
#define SMB_FLAGS2_UNICODE_STRINGS    0x8000
#define SMB_FLAGS2_IS_LONG_NAME       0x0040
#define SMB_FLAGS2_KNOWS_LONG_NAME    0x0001
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_FLAGS2_KNOWS_LONG_NAME`

```
#define SMB_FLAGS2_IS_LONG_NAME       0x0040
#define SMB_FLAGS2_KNOWS_LONG_NAME    0x0001

```

[↑ Back to docs](smb_c_docs.md)

### `SMB_FLAGS2_UNICODE_STRINGS`

```
#define SMB_FLAGS_CASELESS_PATHNAMES  0x08
#define SMB_FLAGS2_UNICODE_STRINGS    0x8000
#define SMB_FLAGS2_IS_LONG_NAME       0x0040
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_FLAGS_CANONICAL_PATHNAMES`

```

#define SMB_FLAGS_CANONICAL_PATHNAMES 0x10
#define SMB_FLAGS_CASELESS_PATHNAMES  0x08
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_FLAGS_CASELESS_PATHNAMES`

```
#define SMB_FLAGS_CANONICAL_PATHNAMES 0x10
#define SMB_FLAGS_CASELESS_PATHNAMES  0x08
#define SMB_FLAGS2_UNICODE_STRINGS    0x8000
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_GENERIC_READ`

```
#define SMB_GENERIC_WRITE             0x40000000
#define SMB_GENERIC_READ              0x80000000
#define SMB_FILE_SHARE_ALL            0x07
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_GENERIC_WRITE`

```
#define SMB_CAP_LARGE_FILES           0x08
#define SMB_GENERIC_WRITE             0x40000000
#define SMB_GENERIC_READ              0x80000000
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_NEGOTIATE`

```
    "SMB_CONNECTING",
    "SMB_NEGOTIATE",
    "SMB_SETUP",
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_NOT_CONNECTED`

```
  static const char * const names[] = {
    "SMB_NOT_CONNECTED",
    "SMB_CONNECTING",
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_OPEN`

```
  SMB_TREE_CONNECT,
  SMB_OPEN,
  SMB_DOWNLOAD,
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_REQUESTING`

```
enum smb_req_state {
  SMB_REQUESTING,
  SMB_TREE_CONNECT,
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_SETUP`

```
    "SMB_NEGOTIATE",
    "SMB_SETUP",
    "SMB_CONNECTED",
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_TREE_CONNECT`

```
  SMB_REQUESTING,
  SMB_TREE_CONNECT,
  SMB_OPEN,
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_TREE_DISCONNECT`

```
  SMB_CLOSE,
  SMB_TREE_DISCONNECT,
  SMB_DONE
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_UPLOAD`

```
  SMB_DOWNLOAD,
  SMB_UPLOAD,
  SMB_CLOSE,
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_WC_CLOSE`

```

#define SMB_WC_CLOSE                  0x03
#define SMB_WC_READ_ANDX              0x0c
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_WC_NT_CREATE_ANDX`

```
#define SMB_WC_TREE_CONNECT_ANDX      0x04
#define SMB_WC_NT_CREATE_ANDX         0x18

```

[↑ Back to docs](smb_c_docs.md)

### `SMB_WC_READ_ANDX`

```
#define SMB_WC_CLOSE                  0x03
#define SMB_WC_READ_ANDX              0x0c
#define SMB_WC_WRITE_ANDX             0x0e
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_WC_SETUP_ANDX`

```
#define SMB_WC_WRITE_ANDX             0x0e
#define SMB_WC_SETUP_ANDX             0x0d
#define SMB_WC_TREE_CONNECT_ANDX      0x04
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_WC_TREE_CONNECT_ANDX`

```
#define SMB_WC_SETUP_ANDX             0x0d
#define SMB_WC_TREE_CONNECT_ANDX      0x04
#define SMB_WC_NT_CREATE_ANDX         0x18
```

[↑ Back to docs](smb_c_docs.md)

### `SMB_WC_WRITE_ANDX`

```
#define SMB_WC_READ_ANDX              0x0c
#define SMB_WC_WRITE_ANDX             0x0e
#define SMB_WC_SETUP_ANDX             0x0d
```

[↑ Back to docs](smb_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](smb_c_docs.md)

### `Send`

```

  /* Send the previous message and check for a response */
  result = smb_send_and_recv(data, &msg);
```

[↑ Back to docs](smb_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](smb_c_docs.md)

### `Start`

```

  /* Start the request */
  if(req->state == SMB_REQUESTING) {
```

[↑ Back to docs](smb_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
```

[↑ Back to docs](smb_c_docs.md)

### `same`

```
  char *path;
  unsigned short tid; /* Even if we connect to the same tree as another */
  unsigned short fid; /* request, the tid will be different *...
```

[↑ Back to docs](smb_c_docs.md)

### `scheme`

```
const struct Curl_handler Curl_handler_smb = {
  "smb",                                /* scheme */
  smb_setup_connection,                 /* setup_c...
```

[↑ Back to docs](smb_c_docs.md)

### `security_flags`

```
  unsigned int impersonation_level;
  unsigned char security_flags;
  unsigned short byte_count;
```

[↑ Back to docs](smb_c_docs.md)

### `security_mode`

```
  unsigned short dialect_index;
  unsigned char security_mode;
  unsigned short max_mpx_count;
```

[↑ Back to docs](smb_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_c_docs.md)

### `send`

```
#include "urldata.h"
#include "sendf.h"
#include "multiif.h"
```

[↑ Back to docs](smb_c_docs.md)

### `send_buf`

```
    return CURLE_OUT_OF_MEMORY;
  smbc->send_buf = malloc(MAX_MESSAGE_SIZE);
  if(!smbc->send_buf)
```

[↑ Back to docs](smb_c_docs.md)

### `send_size`

```
  if(bytes_written != len) {
    smbc->send_size = len;
    smbc->sent = bytes_written;
```

[↑ Back to docs](smb_c_docs.md)

### `sendf`

```
#include "urldata.h"
#include "sendf.h"
#include "multiif.h"
```

[↑ Back to docs](smb_c_docs.md)

### `sent`

```
    smbc->send_size = len;
    smbc->sent = bytes_written;
  }
```

[↑ Back to docs](smb_c_docs.md)

### `server_time_zone`

```
  unsigned int system_time_high;
  unsigned short server_time_zone;
  unsigned char encryption_key_length;
```

[↑ Back to docs](smb_c_docs.md)

### `service`

```
  MSGCATNULL(smbc->share);
  MSGCATNULL(SERVICENAME); /* Match any type of service */
  byte_count = p - msg.bytes;
```

[↑ Back to docs](smb_c_docs.md)

### `session_key`

```
  unsigned int max_raw_size;
  unsigned int session_key;
  unsigned int capabilities;
```

[↑ Back to docs](smb_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](smb_c_docs.md)

### `setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](smb_c_docs.md)

### `setup_connection`

```
/* Local API functions */
static CURLcode smb_setup_connection(struct Curl_easy *data,
                                     struct connectdata *conn);
```

[↑ Back to docs](smb_c_docs.md)

### `share`

```
  unsigned int ext_file_attributes;
  unsigned int share_access;
  unsigned int create_disposition;
```

[↑ Back to docs](smb_c_docs.md)

### `share_access`

```
  unsigned int ext_file_attributes;
  unsigned int share_access;
  unsigned int create_disposition;
```

[↑ Back to docs](smb_c_docs.md)

### `short`

```
  unsigned char nbt_flags;
  unsigned short nbt_length;
  unsigned char magic[4];
```

[↑ Back to docs](smb_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_c_docs.md)

### `signature`

```
  unsigned short pid_high;
  unsigned char signature[8];
  unsigned short pad;
```

[↑ Back to docs](smb_c_docs.md)

### `size`

```
  unsigned short max_number_vcs;
  unsigned int max_buffer_size;
  unsigned int max_raw_size;
```

[↑ Back to docs](smb_c_docs.md)

### `size_t`

```
  char *buf = smbc->recv_buf;
  ssize_t bytes_read;
  size_t nbt_size;
```

[↑ Back to docs](smb_c_docs.md)

### `sizeof`

```
  /* Initialize the request state */
  data->req.p.smb = req = calloc(1, sizeof(struct smb_request));
  if(!req)
```

[↑ Back to docs](smb_c_docs.md)

### `slash`

```
  struct smb_conn *smbc = &conn->proto.smbc;
  char *slash;

```

[↑ Back to docs](smb_c_docs.md)

### `slashes`

```
  size_t byte_count = strlen(conn->host.name) + strlen(smbc->share);
  byte_count += strlen(SERVICENAME) + 5; /* 2 nulls and 3 backslashes */
  if(byt...
```

[↑ Back to docs](smb_c_docs.md)

### `smb`

```

#include "smb.h"
#include "urldata.h"
```

[↑ Back to docs](smb_c_docs.md)

### `smb_close`

```

struct smb_close {
  unsigned char word_count;
```

[↑ Back to docs](smb_c_docs.md)

### `smb_conn`

```
                                     struct connectdata *conn);
static CURLcode smb_connect(struct Curl_easy *data, bool *done);
static CURLcode smb_c...
```

[↑ Back to docs](smb_c_docs.md)

### `smb_conn_state`

```

static void conn_state(struct Curl_easy *data, enum smb_conn_state newstate)
{
```

[↑ Back to docs](smb_c_docs.md)

### `smb_connect`

```
                                     struct connectdata *conn);
static CURLcode smb_connect(struct Curl_easy *data, bool *done);
static CURLcode smb_c...
```

[↑ Back to docs](smb_c_docs.md)

### `smb_connection_state`

```
static CURLcode smb_connect(struct Curl_easy *data, bool *done);
static CURLcode smb_connection_state(struct Curl_easy *data, bool *done);
static CURL...
```

[↑ Back to docs](smb_c_docs.md)

### `smb_disconnect`

```
static CURLcode smb_request_state(struct Curl_easy *data, bool *done);
static CURLcode smb_disconnect(struct Curl_easy *data,
                        ...
```

[↑ Back to docs](smb_c_docs.md)

### `smb_do`

```
static CURLcode smb_connection_state(struct Curl_easy *data, bool *done);
static CURLcode smb_do(struct Curl_easy *data, bool *done);
static CURLcode ...
```

[↑ Back to docs](smb_c_docs.md)

### `smb_flush`

```

static CURLcode smb_flush(struct Curl_easy *data)
{
```

[↑ Back to docs](smb_c_docs.md)

### `smb_format_message`

```

static void smb_format_message(struct Curl_easy *data, struct smb_header *h,
                               unsigned char cmd, size_t len)
```

[↑ Back to docs](smb_c_docs.md)

### `smb_getsock`

```
                               struct connectdata *conn, bool dead);
static int smb_getsock(struct Curl_easy *data, struct connectdata *conn,
        ...
```

[↑ Back to docs](smb_c_docs.md)

### `smb_header`

```

struct smb_header {
  unsigned char nbt_type;
```

[↑ Back to docs](smb_c_docs.md)

### `smb_m`

```
  void *msg = NULL;
  const struct smb_nt_create_response *smb_m;

```

[↑ Back to docs](smb_c_docs.md)

### `smb_negotiate_response`

```

struct smb_negotiate_response {
  struct smb_header h;
```

[↑ Back to docs](smb_c_docs.md)

### `smb_nt_create`

```

struct smb_nt_create {
  unsigned char word_count;
```

[↑ Back to docs](smb_c_docs.md)

### `smb_nt_create_response`

```

struct smb_nt_create_response {
  struct smb_header h;
```

[↑ Back to docs](smb_c_docs.md)

### `smb_parse_url_path`

```
                       curl_socket_t *socks);
static CURLcode smb_parse_url_path(struct Curl_easy *data,
                                   struct con...
```

[↑ Back to docs](smb_c_docs.md)

### `smb_pop_message`

```

static void smb_pop_message(struct connectdata *conn)
{
```

[↑ Back to docs](smb_c_docs.md)

### `smb_read`

```

struct smb_read {
  unsigned char word_count;
```

[↑ Back to docs](smb_c_docs.md)

### `smb_recv_message`

```

static CURLcode smb_recv_message(struct Curl_easy *data, void **msg)
{
```

[↑ Back to docs](smb_c_docs.md)

### `smb_req_state`

```
/* SMB request state */
enum smb_req_state {
  SMB_REQUESTING,
```

[↑ Back to docs](smb_c_docs.md)

### `smb_request`

```
static CURLcode smb_do(struct Curl_easy *data, bool *done);
static CURLcode smb_request_state(struct Curl_easy *data, bool *done);
static CURLcode smb...
```

[↑ Back to docs](smb_c_docs.md)

### `smb_request_state`

```
static CURLcode smb_do(struct Curl_easy *data, bool *done);
static CURLcode smb_request_state(struct Curl_easy *data, bool *done);
static CURLcode smb...
```

[↑ Back to docs](smb_c_docs.md)

### `smb_send`

```

static CURLcode smb_send(struct Curl_easy *data, size_t len,
                         size_t upload_size)
```

[↑ Back to docs](smb_c_docs.md)

### `smb_send_and_recv`

```

static CURLcode smb_send_and_recv(struct Curl_easy *data, void **msg)
{
```

[↑ Back to docs](smb_c_docs.md)

### `smb_send_close`

```

static CURLcode smb_send_close(struct Curl_easy *data)
{
```

[↑ Back to docs](smb_c_docs.md)

### `smb_send_message`

```

static CURLcode smb_send_message(struct Curl_easy *data, unsigned char cmd,
                                 const void *msg, size_t msg_len)
```

[↑ Back to docs](smb_c_docs.md)

### `smb_send_negotiate`

```

static CURLcode smb_send_negotiate(struct Curl_easy *data)
{
```

[↑ Back to docs](smb_c_docs.md)

### `smb_send_open`

```

static CURLcode smb_send_open(struct Curl_easy *data)
{
```

[↑ Back to docs](smb_c_docs.md)

### `smb_send_read`

```

static CURLcode smb_send_read(struct Curl_easy *data)
{
```

[↑ Back to docs](smb_c_docs.md)

### `smb_send_setup`

```

static CURLcode smb_send_setup(struct Curl_easy *data)
{
```

[↑ Back to docs](smb_c_docs.md)

### `smb_send_tree_connect`

```

static CURLcode smb_send_tree_connect(struct Curl_easy *data)
{
```

[↑ Back to docs](smb_c_docs.md)

### `smb_send_tree_disconnect`

```

static CURLcode smb_send_tree_disconnect(struct Curl_easy *data)
{
```

[↑ Back to docs](smb_c_docs.md)

### `smb_send_write`

```

static CURLcode smb_send_write(struct Curl_easy *data)
{
```

[↑ Back to docs](smb_c_docs.md)

### `smb_setup`

```

struct smb_setup {
  unsigned char word_count;
```

[↑ Back to docs](smb_c_docs.md)

### `smb_setup_connection`

```
/* Local API functions */
static CURLcode smb_setup_connection(struct Curl_easy *data,
                                     struct connectdata *conn);
```

[↑ Back to docs](smb_c_docs.md)

### `smb_swap16`

```
  defined(__OS400__)
static unsigned short smb_swap16(unsigned short x)
{
```

[↑ Back to docs](smb_c_docs.md)

### `smb_swap32`

```

static unsigned int smb_swap32(unsigned int x)
{
```

[↑ Back to docs](smb_c_docs.md)

### `smb_swap64`

```

static curl_off_t smb_swap64(curl_off_t x)
{
```

[↑ Back to docs](smb_c_docs.md)

### `smb_tree_connect`

```

struct smb_tree_connect {
  unsigned char word_count;
```

[↑ Back to docs](smb_c_docs.md)

### `smb_tree_disconnect`

```

struct smb_tree_disconnect {
  unsigned char word_count;
```

[↑ Back to docs](smb_c_docs.md)

### `smb_write`

```

struct smb_write {
  struct smb_header h;
```

[↑ Back to docs](smb_c_docs.md)

### `smbc`

```
{
  struct smb_conn *smbc = &data->conn->proto.smbc;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
```

[↑ Back to docs](smb_c_docs.md)

### `smbs`

```
 */
const struct Curl_handler Curl_handler_smbs = {
  "smbs",                               /* scheme */
```

[↑ Back to docs](smb_c_docs.md)

### `sock`

```
                               struct connectdata *conn, bool dead);
static int smb_getsock(struct Curl_easy *data, struct connectdata *conn,
        ...
```

[↑ Back to docs](smb_c_docs.md)

### `socks`

```
static int smb_getsock(struct Curl_easy *data, struct connectdata *conn,
                       curl_socket_t *socks);
static CURLcode smb_parse_url_p...
```

[↑ Back to docs](smb_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_c_docs.md)

### `ssize_t`

```
  char *buf = smbc->recv_buf;
  ssize_t bytes_read;
  size_t nbt_size;
```

[↑ Back to docs](smb_c_docs.md)

### `ssl_done`

```
    if((conn->handler->flags & PROTOPT_SSL)) {
      bool ssl_done = FALSE;
      result = Curl_conn_connect(data, FIRSTSOCKET, FALSE, &ssl_done);
```

[↑ Back to docs](smb_c_docs.md)

### `state`

```
static CURLcode smb_connect(struct Curl_easy *data, bool *done);
static CURLcode smb_connection_state(struct Curl_easy *data, bool *done);
static CURL...
```

[↑ Back to docs](smb_c_docs.md)

### `static`

```
/* Local API functions */
static CURLcode smb_setup_connection(struct Curl_easy *data,
                                     struct connectdata *conn);
```

[↑ Back to docs](smb_c_docs.md)

### `status`

```
  unsigned char command;
  unsigned int status;
  unsigned char flags;
```

[↑ Back to docs](smb_c_docs.md)

### `still`

```

  /* Check if there is still data to be sent */
  if(smbc->send_size || smbc->upload_size)
```

[↑ Back to docs](smb_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_c_docs.md)

### `strchr`

```
  /* Parse the username, domain, and password */
  slash = strchr(conn->user, '/');
  if(!slash)
```

[↑ Back to docs](smb_c_docs.md)

### `strcpy`

```
  do {                                          \
    strcpy(p, (str));                           \
    p += strlen(str);                           \
```

[↑ Back to docs](smb_c_docs.md)

### `strdup`

```
    smbc->user = slash + 1;
    smbc->domain = strdup(conn->user);
    if(!smbc->domain)
```

[↑ Back to docs](smb_c_docs.md)

### `string`

```

/* Append a string to an SMB message */
#define MSGCAT(str)                             \
```

[↑ Back to docs](smb_c_docs.md)

### `strlen`

```
    strcpy(p, (str));                           \
    p += strlen(str);                           \
  } while(0)
```

[↑ Back to docs](smb_c_docs.md)

### `struct`

```
/*
 * Definitions for SMB protocol data structures
 */
```

[↑ Back to docs](smb_c_docs.md)

### `structures`

```
/*
 * Definitions for SMB protocol data structures
 */
```

[↑ Back to docs](smb_c_docs.md)

### `switch`

```

  switch(smbc->state) {
  case SMB_NEGOTIATE:
```

[↑ Back to docs](smb_c_docs.md)

### `system_time_high`

```
  unsigned int system_time_low;
  unsigned int system_time_high;
  unsigned short server_time_zone;
```

[↑ Back to docs](smb_c_docs.md)

### `system_time_low`

```
  unsigned int capabilities;
  unsigned int system_time_low;
  unsigned int system_time_high;
```

[↑ Back to docs](smb_c_docs.md)


## T

### `TIME_T_MAX`

```
#if SIZEOF_TIME_T < SIZEOF_CURL_OFF_T
  if(timestamp > TIME_T_MAX)
    *out = TIME_T_MAX;
```

[↑ Back to docs](smb_c_docs.md)

### `TIME_T_MIN`

```
    *out = TIME_T_MAX;
  else if(timestamp < TIME_T_MIN)
    *out = TIME_T_MIN;
```

[↑ Back to docs](smb_c_docs.md)

### `Technologies`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Bill Nagel <wnagel@tycoint.com>, Exacq Technologies
 *
```

[↑ Back to docs](smb_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_c_docs.md)

### `There`

```
  msg = (struct smb_write *)smbc->send_buf;
  if(upload_size >= MAX_PAYLOAD_SIZE - 1) /* There is one byte of padding */
    upload_size = MAX_PAYLOAD...
```

[↑ Back to docs](smb_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_c_docs.md)

### `terminated`

```

/* Append a null-terminated string to an SMB message */
#define MSGCATNULL(str)                         \
```

[↑ Back to docs](smb_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](smb_c_docs.md)

### `there`

```

  /* Check if there is data in the transfer buffer */
  if(!smbc->send_size && smbc->upload_size) {
```

[↑ Back to docs](smb_c_docs.md)

### `things`

```

/* this should setup things in the connection, not in the easy
   handle */
```

[↑ Back to docs](smb_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](smb_c_docs.md)


## U

### `URL`

```

#if !defined(CURL_DISABLE_SMB) && defined(USE_CURL_NTLM_CORE)

```

[↑ Back to docs](smb_c_docs.md)

### `USE_CURL_NTLM_CORE`

```

#if !defined(CURL_DISABLE_SMB) && defined(USE_CURL_NTLM_CORE)

```

[↑ Back to docs](smb_c_docs.md)

### `USE_SSL`

```

#ifdef USE_SSL
/*
```

[↑ Back to docs](smb_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smb_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](smb_c_docs.md)

### `Windows`

```
/*
 * Convert a timestamp from the Windows world (100 nsec units from 1 Jan 1601)
 * to Posix time. Cap the output to fit within a time_t.
```

[↑ Back to docs](smb_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](smb_c_docs.md)


## Z

### `ZERO_NULL`

```
  smb_do,                               /* do_it */
  ZERO_NULL,                            /* done */
  ZERO_NULL,                            /* do_m...
```

[↑ Back to docs](smb_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
