# Keywords Index: wolfssh.c

**Source:** `third_party/curl/lib/vssh/wolfssh.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](wolfssh_c_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `aborts`

```
              /* this checks for greater-than only to make sure that the
                 CURL_READFUNC_ABORT return code still aborts */
            ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `accordingly`

```
           out readable as the underlying libssh2 sftp send function will deal
           with both accordingly */
        data->state.select_bits = C...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `actual`

```
        if(!sshc->homedir)
          sshc->actualcode = CURLE_OUT_OF_MEMORY;
        wolfSSH_SFTPNAME_list_free(name);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `actualcode`

```
        if(!sshc->homedir)
          sshc->actualcode = CURLE_OUT_OF_MEMORY;
        wolfSSH_SFTPNAME_list_free(name);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `actuallyread`

```

            size_t actuallyread;
            Curl_set_in_callback(data, true);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `again`

```
 * to will be set to TRUE if the wolfssh function returns EAGAIN meaning it
 * wants to be called again when the socket is ready
 */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `all`

```

  data->req.p.ssh = ssh = calloc(1, sizeof(struct SSHPROTO));
  if(!ssh)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `already`

```

  /* initialize per-handle data if not already */
  if(!data->req.p.ssh)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `amount`

```
      if(data->state.resume_from > 0) {
        /* Let's read off the proper amount of bytes from the input. */
        int seekerr = CURL_SEEKFUNC_OK...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](wolfssh_c_docs.md)

### `anything`

```

        /* since we do not really wait for anything at this point, we want the
           state machine to move on as soon as possible so we set a ve...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `append`

```

      if(data->set.remote_append)
        /* Try to open for append, but create if nonexisting */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `aprintf`

```
        while(name) {
          char *line = aprintf("%s\n",
                               data->set.list_only ?
```

[↑ Back to docs](wolfssh_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](wolfssh_c_docs.md)

### `around`

```
  if(conn->proto.sshc.ssh_session) {
    /* only if there is a session still around to use! */
    state(data, SSH_SFTP_SHUTDOWN);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `attach`

```
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,                            /* attach connection */
  PORT_SSH,            ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `attempt`

```
  sshc->actualcode = CURLE_OK; /* reset error code */
  sshc->secondCreateDirs = 0;   /* reset the create dir attempt state
                          ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `attrs`

```
      word32 flags;
      WS_SFTP_FILEATRB createattrs;
      if(data->state.resume_from) {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `authdata`

```
static int userauth(byte authtype,
                    WS_UserAuthData* authdata,
                    void *ctx)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `authentication`

```

  /* set callback for authentication */
  wolfSSH_SetUserAuth(sshc->ctx, userauth);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `authtype`

```

static int userauth(byte authtype,
                    WS_UserAuthData* authdata,
```

[↑ Back to docs](wolfssh_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)


## B

### `Bad`

```
            if(size < 0) {
              failf(data, "Bad file size (%" CURL_FORMAT_CURL_OFF_T ")", size);
              return CURLE_BAD_DOWNLOAD_RES...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](wolfssh_c_docs.md)

### `become`

```

      /* wait for the socket to become ready */
      (void)Curl_socket_check(fd_read, CURL_SOCKET_BAD, fd_write,
```

[↑ Back to docs](wolfssh_c_docs.md)

### `before`

```
      else
        /* Clear file before writing (normal behavior) */
        flags = WOLFSSH_FXF_WRITE|WOLFSSH_FXF_CREAT|WOLFSSH_FXF_TRUNC;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `behavior`

```
      else
        /* Clear file before writing (normal behavior) */
        flags = WOLFSSH_FXF_WRITE|WOLFSSH_FXF_CREAT|WOLFSSH_FXF_TRUNC;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `bit`

```
  /* We default to persistent connections. We set this already in this connect
     function to make the reuse checks properly be able to check this b...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `bitmap`

```
{
  int bitmap = GETSOCK_BLANK;
  int dir = conn->waitfor;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `bitmask`

```
      else {
        /* store this original bitmask setup to use later on if we cannot
           figure out a "real" bitmask */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `bits`

```

      /* not set by Curl_xfer_setup to preserve keepon bits */
      conn->sockfd = conn->writesockfd;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `block`

```
 * wssh_statemach_act() runs the SSH state machine as far as it can without
 * blocking and without reaching the end. The data the pointer 'block' poi...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `blocking`

```
 * wssh_statemach_act() runs the SSH state machine as far as it can without
 * blocking and without reaching the end. The data the pointer 'block' poi...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `bool`

```

static CURLcode wssh_connect(struct Curl_easy *data, bool *done);
static CURLcode wssh_multi_statemach(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `both`

```
           out readable as the underlying libssh2 sftp send function will deal
           with both accordingly */
        data->state.select_bits = C...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `break`

```
      state(data, SSH_S_STARTUP);
      break;

```

[↑ Back to docs](wolfssh_c_docs.md)

### `buffer`

```

void Curl_ssh_version(char *buffer, size_t buflen)
{
```

[↑ Back to docs](wolfssh_c_docs.md)

### `buflen`

```

void Curl_ssh_version(char *buffer, size_t buflen)
{
```

[↑ Back to docs](wolfssh_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `byte`

```

/* return number of sent bytes */
static ssize_t wsftp_send(struct Curl_easy *data, int sockindex,
```

[↑ Back to docs](wolfssh_c_docs.md)

### `bytes`

```

/* return number of sent bytes */
static ssize_t wsftp_send(struct Curl_easy *data, int sockindex,
```

[↑ Back to docs](wolfssh_c_docs.md)


## C

### `CLIENTWRITE_BODY`

```
          }
          result = Curl_client_write(data, CLIENTWRITE_BODY,
                                     line, strlen(line));
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CLOSE`

```
  CURLPROTO_SCP,                        /* protocol */
  PROTOPT_DIRLOCK | PROTOPT_CLOSEACTION
  | PROTOPT_NOURLQUERY                  /* flags */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
      if(Curl_pgrsUpdate(data))
        return CURLE_ABORTED_BY_CALLBACK;

```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURLE_AGAIN`

```
    conn->waitfor = KEEP_RECV;
    *err = CURLE_AGAIN;
    return -1;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURLE_BAD_DOWNLOAD_RESUME`

```
              failf(data, "Bad file size (%" CURL_FORMAT_CURL_OFF_T ")", size);
              return CURLE_BAD_DOWNLOAD_RESUME;
            }
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURLE_FAILED_INIT`

```
  wolfSSH_CTX_free(sshc->ctx);
  return CURLE_FAILED_INIT;
}
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURLE_FTP_COULDNT_USE_REST`

```
            failf(data, "Could not seek stream");
            return CURLE_FTP_COULDNT_USE_REST;
          }
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
        failf(data, "Operation timed out");
        return CURLE_OPERATION_TIMEDOUT;
      }
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!ssh)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURLE_SSH`

```
        state(data, SSH_STOP);
        return CURLE_SSH;
      }
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURLPROTO_SCP`

```
  PORT_SSH,                             /* defport */
  CURLPROTO_SCP,                        /* protocol */
  PROTOPT_DIRLOCK | PROTOPT_CLOSEACTION
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURLPROTO_SFTP`

```
  PORT_SSH,                             /* defport */
  CURLPROTO_SFTP,                       /* protocol */
  CURLPROTO_SFTP,                       /...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURL_CSELECT_IN`

```
         with both accordingly */
      data->state.select_bits = CURL_CSELECT_IN;

```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURL_CSELECT_OUT`

```
           with both accordingly */
        data->state.select_bits = CURL_CSELECT_OUT;

```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
  struct ssh_conn *sshc = &conn->proto.sshc;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
  DEBUGASSERT(rc == (int)len);
  infof(data, "sent %zu bytes SFTP from offset %" CURL_FORMAT_CURL_OFF_T,
        len, sshc->offset);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURL_READFUNC_ABORT`

```
              /* this checks for greater-than only to make sure that the
                 CURL_READFUNC_ABORT return code still aborts */
            ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURL_SEEKFUNC_CANTSEEK`

```

          if(seekerr != CURL_SEEKFUNC_CANTSEEK) {
            failf(data, "Could not seek stream");
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURL_SEEKFUNC_OK`

```
        /* Let's read off the proper amount of bytes from the input. */
        int seekerr = CURL_SEEKFUNC_OK;
        if(data->set.seek_func) {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURL_SOCKET_BAD`

```
      curl_socket_t sock = conn->sock[FIRSTSOCKET];
      curl_socket_t fd_read = CURL_SOCKET_BAD;
      curl_socket_t fd_write = CURL_SOCKET_BAD;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURL_XFER_RECV`

```
      }
      Curl_xfer_setup1(data, CURL_XFER_RECV, data->req.size, FALSE);

```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURL_XFER_SEND`

```
      /* upload data */
      Curl_xfer_setup1(data, CURL_XFER_SEND, -1, FALSE);

```

[↑ Back to docs](wolfssh_c_docs.md)

### `CURLcode`

```

static CURLcode wssh_connect(struct Curl_easy *data, bool *done);
static CURLcode wssh_multi_statemach(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Clear`

```
      else
        /* Clear file before writing (normal behavior) */
        flags = WOLFSSH_FXF_WRITE|WOLFSSH_FXF_CREAT|WOLFSSH_FXF_TRUNC;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Could`

```
          if(seekerr != CURL_SEEKFUNC_CANTSEEK) {
            failf(data, "Could not seek stream");
            return CURLE_FTP_COULDNT_USE_REST;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_client_write`

```
          }
          result = Curl_client_write(data, CLIENTWRITE_BODY,
                                     line, strlen(line));
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_conn_is_connected`

```

  *connected = Curl_conn_is_connected(data->conn, FIRSTSOCKET);

```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_easy`

```

static CURLcode wssh_connect(struct Curl_easy *data, bool *done);
static CURLcode wssh_multi_statemach(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_expire`

```
           timeout here */
        Curl_expire(data, 0, EXPIRE_RUN_NOW);

```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_getworkingpath`

```
    case SSH_SFTP_QUOTE_INIT:
      result = Curl_getworkingpath(data, sshc->homedir, &sftp_scp->path);
      if(result) {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_scp = {
  "SCP",                                /* scheme */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_handler_scp`

```

const struct Curl_handler Curl_handler_scp = {
  "SCP",                                /* scheme */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_handler_sftp`

```

const struct Curl_handler Curl_handler_sftp = {
  "SFTP",                               /* scheme */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_memdup0`

```
      else if(name && (rc == WS_SUCCESS)) {
        sshc->homedir = Curl_memdup0(name->fName, name->fSz);
        if(!sshc->homedir)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_now`

```
    timediff_t left = 1000;
    struct curltime now = Curl_now();

```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_pgrsDone`

```
    Curl_safefree(sftp_scp->path);
  if(Curl_pgrsDone(data))
    return CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_pgrsSetDownloadCounter`

```
  Curl_pgrsSetUploadCounter(data, 0);
  Curl_pgrsSetDownloadCounter(data, 0);
  Curl_pgrsSetUploadSize(data, -1);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_pgrsSetDownloadSize`

```
        data->req.maxdownload = -1;
        Curl_pgrsSetDownloadSize(data, -1);
        return CURLE_SSH;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```

  Curl_pgrsSetUploadCounter(data, 0);
  Curl_pgrsSetDownloadCounter(data, 0);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_pgrsSetUploadSize`

```
          data->req.size = data->state.infilesize;
          Curl_pgrsSetUploadSize(data, data->state.infilesize);
        }
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_pgrsUpdate`

```
    if(!disconnect) {
      if(Curl_pgrsUpdate(data))
        return CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_safefree`

```
    case SSH_SFTP_SHUTDOWN:
      Curl_safefree(sshc->homedir);
      wolfSSH_free(sshc->ssh_session);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_set_in_callback`

```
        if(data->set.seek_func) {
          Curl_set_in_callback(data, true);
          seekerr = data->set.seek_func(data->set.seek_client,
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_socket_check`

```
      /* wait for the socket to become ready */
      (void)Curl_socket_check(fd_read, CURL_SOCKET_BAD, fd_write,
                              left>1...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_speedcheck`

```

      result = Curl_speedcheck(data, now);
      if(result)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_ssh_cleanup`

```
}
void Curl_ssh_cleanup(void)
{
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_ssh_init`

```

CURLcode Curl_ssh_init(void)
{
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_ssh_version`

```

void Curl_ssh_version(char *buffer, size_t buflen)
{
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_timeleft`

```

      left = Curl_timeleft(data, NULL, FALSE);
      if(left < 0) {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_xfer_setup`

```
      /* upload data */
      Curl_xfer_setup1(data, CURL_XFER_SEND, -1, FALSE);

```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_xfer_setup1`

```
      /* upload data */
      Curl_xfer_setup1(data, CURL_XFER_SEND, -1, FALSE);

```

[↑ Back to docs](wolfssh_c_docs.md)

### `Curl_xfer_setup_nop`

```
        /* no data to transfer */
        Curl_xfer_setup_nop(data);
        infof(data, "File already completely downloaded");
```

[↑ Back to docs](wolfssh_c_docs.md)

### `callback`

```
  struct Curl_easy *data = ctx;
  DEBUGF(infof(data, "wolfssh callback: type %s",
               authtype == WOLFSSH_USERAUTH_PASSWORD ? "PASSWORD" :
```

[↑ Back to docs](wolfssh_c_docs.md)

### `called`

```
 * to will be set to TRUE if the wolfssh function returns EAGAIN meaning it
 * wants to be called again when the socket is ready
 */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `calloc`

```

  data->req.p.ssh = ssh = calloc(1, sizeof(struct SSHPROTO));
  if(!ssh)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `can`

```
/*
 * wssh_statemach_act() runs the SSH state machine as far as it can without
 * blocking and without reaching the end. The data the pointer 'block' ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `cannot`

```
          }
          /* seekerr == CURL_SEEKFUNC_CANTSEEK (cannot seek to offset) */
          do {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `case`

```
    switch(sshc->state) {
    case SSH_INIT:
      state(data, SSH_S_STARTUP);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `cfilters`

```
#include "urldata.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `change`

```
 */
/* This is the ONLY way to change SSH state! */
static void state(struct Curl_easy *data, sshstate nowstate)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `char`

```
  /* for debug purposes */
  static const char * const names[] = {
    "SSH_STOP",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `check`

```
#include "transfer.h"
#include "speedcheck.h"
#include "select.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `checks`

```
  /* We default to persistent connections. We set this already in this connect
     function to make the reuse checks properly be able to check this b...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `clear`

```

  data->req.keepon = 0; /* clear all bits */
  return result;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `close`

```
      if(result) {
        /* this should never occur; the close state should be entered
           at the time the error occurs */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `code`

```

static CURLcode wssh_connect(struct Curl_easy *data, bool *done);
static CURLcode wssh_multi_statemach(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `command`

```
      if(data->set.quote) {
        infof(data, "Sending quote commands");
        sshc->quote_item = data->set.quote;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `commands`

```
      if(data->set.quote) {
        infof(data, "Sending quote commands");
        sshc->quote_item = data->set.quote;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `complete`

```
        Curl_xfer_setup_nop(data);
        infof(data, "File already completely downloaded");
        state(data, SSH_STOP);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `completely`

```
        Curl_xfer_setup_nop(data);
        infof(data, "File already completely downloaded");
        state(data, SSH_STOP);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "sendf.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "sendf.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                            /* do_more */
  wssh_connect,                         /* connect_it */
  wssh_multi_statemach,                ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `connectdata`

```
static CURLcode wscp_disconnect(struct Curl_easy *data,
                                struct connectdata *conn,
                                bool...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `connected`

```
      }
      infof(data, "wolfssh connected");
      state(data, SSH_STOP);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `connecting`

```
  wssh_connect,                         /* connect_it */
  wssh_multi_statemach,                 /* connecting */
  wscp_doing,                       ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `connection`

```
                                struct connectdata *conn,
                                bool dead_connection);
#endif
```

[↑ Back to docs](wolfssh_c_docs.md)

### `connection_check`

```
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,               ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `connections`

```

  /* We default to persistent connections. We set this already in this connect
     function to make the reuse checks properly be able to check this ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `connkeep`

```
     function to make the reuse checks properly be able to check this bit. */
  connkeep(conn, "SSH default");

```

[↑ Back to docs](wolfssh_c_docs.md)

### `const`

```

const struct Curl_handler Curl_handler_scp = {
  "SCP",                                /* scheme */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `context`

```
  if(!sshc->ctx) {
    failf(data, "No wolfSSH context");
    goto error;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `correct`

```

      /* If we have a restart point then we need to seek to the correct
         position. */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `create`

```
      word32 flags;
      WS_SFTP_FILEATRB createattrs;
      if(data->state.resume_from) {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `createattrs`

```
      word32 flags;
      WS_SFTP_FILEATRB createattrs;
      if(data->state.resume_from) {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `ctx`

```
                    WS_UserAuthData* authdata,
                    void *ctx)
{
```

[↑ Back to docs](wolfssh_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `curl_off_t`

```
          else {
            curl_off_t size = ((curl_off_t)attrs.sz[1] << 32) | attrs.sz[0];
            if(size < 0) {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `curl_path`

```
#include "progress.h"
#include "curl_path.h"
#include "strtoofft.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](wolfssh_c_docs.md)

### `curl_socket_t`

```
                        struct connectdata *conn,
                        curl_socket_t *sock);
static CURLcode wssh_setup_connection(struct Curl_easy...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `curltime`

```
    timediff_t left = 1000;
    struct curltime now = Curl_now();

```

[↑ Back to docs](wolfssh_c_docs.md)

### `curlx_sotouz`

```
                (curl_off_t)sizeof(scratch)) ?
              sizeof(scratch) : curlx_sotouz(data->state.resume_from - passed);

```

[↑ Back to docs](wolfssh_c_docs.md)


## D

### `DEBUGASSERT`

```
  /* a precaution to make sure the lists are in sync */
  DEBUGASSERT(sizeof(names)/sizeof(names[0]) == SSH_LAST);

```

[↑ Back to docs](wolfssh_c_docs.md)

### `DEBUGBUILD`

```
  struct ssh_conn *sshc = &conn->proto.sshc;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `DEBUGF`

```
  struct Curl_easy *data = ctx;
  DEBUGF(infof(data, "wolfssh callback: type %s",
               authtype == WOLFSSH_USERAUTH_PASSWORD ? "PASSWORD" :
```

[↑ Back to docs](wolfssh_c_docs.md)

### `DISCONNECT`

```
    "SSH_SCP_CHANNEL_FREE",
    "SSH_SESSION_DISCONNECT",
    "SSH_SESSION_FREE",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `DONE`

```
    "SSH_AUTH_GSSAPI",
    "SSH_AUTH_DONE",
    "SSH_SFTP_INIT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `data`

```
#include <wolfssh/wolfsftp.h>
#include "urldata.h"
#include "cfilters.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `dead`

```
                                struct connectdata *conn,
                                bool dead_connection);
#endif
```

[↑ Back to docs](wolfssh_c_docs.md)

### `dead_connection`

```
                                struct connectdata *conn,
                                bool dead_connection);
#endif
```

[↑ Back to docs](wolfssh_c_docs.md)

### `deal`

```
        /* we want to use the _sending_ function even when the socket turns
           out readable as the underlying libssh2 sftp send function will ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](wolfssh_c_docs.md)

### `decrease`

```

        /* now, decrease the size of the read */
        if(data->state.infilesize > 0) {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `decrypted`

```
/*
 * Return number of received (decrypted) bytes
 * or <0 on error
```

[↑ Back to docs](wolfssh_c_docs.md)

### `default`

```

  /* We default to persistent connections. We set this already in this connect
     function to make the reuse checks properly be able to check this ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `defined`

```
  struct ssh_conn *sshc = &conn->proto.sshc;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `defport`

```
  ZERO_NULL,                            /* attach connection */
  PORT_SSH,                             /* defport */
  CURLPROTO_SCP,                ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](wolfssh_c_docs.md)

### `did`

```
    *done = (sshc->state == SSH_STOP) ? TRUE : FALSE;
    /* if there is no error, it is not done and it did not EWOULDBLOCK, then
       try again */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `dir`

```
      else if(name && (rc == WS_SUCCESS)) {
        sshc->homedir = Curl_memdup0(name->fName, name->fSz);
        if(!sshc->homedir)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `directory`

```
      else
        rc = WS_SUCCESS; /* directory listing */
      if(rc == WS_WANT_READ) {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `disconnect`

```
                           bool *dophase_done);
static CURLcode wscp_disconnect(struct Curl_easy *data,
                                struct connect...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](wolfssh_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](wolfssh_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `do_it`

```
  wssh_setup_connection,                /* setup_connection */
  wssh_do,                              /* do_it */
  wscp_done,                       ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `do_more`

```
  wscp_done,                            /* done */
  ZERO_NULL,                            /* do_more */
  wssh_connect,                         /* co...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `doing`

```
                          CURLcode, bool premature);
static CURLcode wscp_doing(struct Curl_easy *data,
                           bool *dophase_done)...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `doing_getsock`

```
  wssh_getsock,                         /* proto_getsock */
  wssh_getsock,                         /* doing_getsock */
  ZERO_NULL,                  ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `domore_getsock`

```
  wssh_getsock,                         /* doing_getsock */
  ZERO_NULL,                            /* domore_getsock */
  wssh_getsock,              ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `done`

```

static CURLcode wssh_connect(struct Curl_easy *data, bool *done);
static CURLcode wssh_multi_statemach(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `dophase_done`

```
static CURLcode wscp_doing(struct Curl_easy *data,
                           bool *dophase_done);
static CURLcode wscp_disconnect(struct Curl_easy *d...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `download`

```
        data->req.size = -1;
        data->req.maxdownload = -1;
        Curl_pgrsSetDownloadSize(data, -1);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `downloaded`

```
        Curl_xfer_setup_nop(data);
        infof(data, "File already completely downloaded");
        state(data, SSH_STOP);
```

[↑ Back to docs](wolfssh_c_docs.md)


## E

### `EAGAIN`

```
 * blocking and without reaching the end. The data the pointer 'block' points
 * to will be set to TRUE if the wolfssh function returns EAGAIN meaning...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `EWOULDBLOCK`

```
    *done = (sshc->state == SSH_STOP) ? TRUE : FALSE;
    /* if there is no error, it is not done and it did not EWOULDBLOCK, then
       try again */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `EXPIRE_RUN_NOW`

```
           timeout here */
        Curl_expire(data, 0, EXPIRE_RUN_NOW);

```

[↑ Back to docs](wolfssh_c_docs.md)

### `Error`

```
  if(WS_SUCCESS != wolfSSH_Init()) {
    DEBUGF(fprintf(stderr, "Error: wolfSSH_Init failed\n"));
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `else`

```
  }
  else if(rc == WS_WANT_WRITE) {
    conn->waitfor = KEEP_SEND;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `end`

```
#include "connect.h"
#include "sendf.h"
#include "progress.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `endif`

```
                                bool dead_connection);
#endif
static CURLcode wsftp_done(struct Curl_easy *data,
```

[↑ Back to docs](wolfssh_c_docs.md)

### `entered`

```
      if(result) {
        /* this should never occur; the close state should be entered
           at the time the error occurs */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `err`

```
static ssize_t wscp_send(struct Curl_easy *data, int sockindex,
                         const void *mem, size_t len, CURLcode *err)
{
```

[↑ Back to docs](wolfssh_c_docs.md)

### `error`

```
  if(rc == WS_FATAL_ERROR)
    rc = wolfSSH_get_error(sshc->ssh_session);
  if(rc == WS_WANT_READ) {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `even`

```

        /* we want to use the _sending_ function even when the socket turns
           out readable as the underlying libssh2 sftp send function will...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)


## F

### `FALSE`

```
  int rc = 0;
  *block = FALSE; /* we are not blocking by default */

```

[↑ Back to docs](wolfssh_c_docs.md)

### `FIRSTSOCKET`

```
  struct ssh_conn *sshc;
  curl_socket_t sock = conn->sock[FIRSTSOCKET];
  int rc;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Failed`

```
                 CURL_READFUNC_ABORT return code still aborts */
              failf(data, "Failed to read data");
              return CURLE_FTP_COUL...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `File`

```
        Curl_xfer_setup_nop(data);
        infof(data, "File already completely downloaded");
        state(data, SSH_STOP);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `failed`

```
  if(rc != WS_SUCCESS) {
    failf(data, "wolfSSH failed to set username");
    goto error;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `failf`

```
  if(rc < 0) {
    failf(data, "wolfSSH_SFTP_SendWritePacket returned %d", rc);
    return -1;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `false`

```
                                        data->state.resume_from, SEEK_SET);
          Curl_set_in_callback(data, false);
        }
```

[↑ Back to docs](wolfssh_c_docs.md)

### `family`

```
  CURLPROTO_SFTP,                       /* protocol */
  CURLPROTO_SFTP,                       /* family */
  PROTOPT_DIRLOCK | PROTOPT_CLOSEACTION
```

[↑ Back to docs](wolfssh_c_docs.md)

### `far`

```
/*
 * wssh_statemach_act() runs the SSH state machine as far as it can without
 * blocking and without reaching the end. The data the pointer 'block' ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `fd_read`

```
      curl_socket_t sock = conn->sock[FIRSTSOCKET];
      curl_socket_t fd_read = CURL_SOCKET_BAD;
      curl_socket_t fd_write = CURL_SOCKET_BAD;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `fd_write`

```
      curl_socket_t fd_read = CURL_SOCKET_BAD;
      curl_socket_t fd_write = CURL_SOCKET_BAD;
      if(dir == KEEP_RECV)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `figure`

```
        /* store this original bitmask setup to use later on if we cannot
           figure out a "real" bitmask */
        sshc->orig_waitfor = data-...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](wolfssh_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `first`

```

  /* start the first command in the DO phase */
  state(data, SSH_SFTP_QUOTE_INIT);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `fixed`

```
  (void)data;
  (void)sockindex; /* we only support SCP on the fixed known primary socket */
  (void)mem;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `flags`

```
  PROTOPT_DIRLOCK | PROTOPT_CLOSEACTION
  | PROTOPT_NOURLQUERY                  /* flags */
};
```

[↑ Back to docs](wolfssh_c_docs.md)

### `for`

```
  ZERO_NULL,                            /* domore_getsock */
  wssh_getsock,                         /* perform_getsock */
  wscp_disconnect,         ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `fprintf`

```
  if(WS_SUCCESS != wolfSSH_Init()) {
    DEBUGF(fprintf(stderr, "Error: wolfSSH_Init failed\n"));
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `fread_func`

```
            Curl_set_in_callback(data, true);
            actuallyread = data->state.fread_func(scratch, 1,
                                          ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `free`

```
error:
  wolfSSH_free(sshc->ssh_session);
  wolfSSH_CTX_free(sshc->ctx);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `from`

```
  if(sshc->state != nowstate) {
    infof(data, "wolfssh %p state change from %s to %s",
          (void *)sshc, names[sshc->state], names[nowstate]);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `function`

```
  /* We default to persistent connections. We set this already in this connect
     function to make the reuse checks properly be able to check this b...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `functions`

```
/* generic done function for both SCP and SFTP called from their specific
   done functions */
static CURLcode wssh_done(struct Curl_easy *data, CURLc...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)


## G

### `GETSOCK_BLANK`

```
{
  int bitmap = GETSOCK_BLANK;
  int dir = conn->waitfor;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `GETSOCK_READSOCK`

```
  if(dir == KEEP_RECV)
    bitmap |= GETSOCK_READSOCK(FIRSTSOCKET);
  else if(dir == KEEP_SEND)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `GETSOCK_WRITESOCK`

```
  else if(dir == KEEP_SEND)
    bitmap |= GETSOCK_WRITESOCK(FIRSTSOCKET);

```

[↑ Back to docs](wolfssh_c_docs.md)

### `generic`

```
/*
 * The DO function is generic for both protocols.
 */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `get_filetime`

```
    case SSH_SFTP_GETINFO:
      if(data->set.get_filetime) {
        state(data, SSH_SFTP_FILETIME);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `goto`

```
    failf(data, "No wolfSSH context");
    goto error;
  }
```

[↑ Back to docs](wolfssh_c_docs.md)

### `greater`

```
            if((actuallyread == 0) || (actuallyread > readthisamountnow)) {
              /* this checks for greater-than only to make sure that the
 ...
```

[↑ Back to docs](wolfssh_c_docs.md)


## H

### `handle`

```
/*
 * SCP protocol handler.
 */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `handler`

```
/*
 * SCP protocol handler.
 */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `here`

```
           state machine to move on as soon as possible so we set a very short
           timeout here */
        Curl_expire(data, 0, EXPIRE_RUN_NOW)...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `homedir`

```
      else if(name && (rc == WS_SUCCESS)) {
        sshc->homedir = Curl_memdup0(name->fName, name->fSz);
        if(!sshc->homedir)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `ifdef`

```

#ifdef USE_WOLFSSH

```

[↑ Back to docs](wolfssh_c_docs.md)

### `ignore`

```
      (void)Curl_socket_check(fd_read, CURL_SOCKET_BAD, fd_write,
                              left>1000?1000:left); /* ignore result */
    }
```

[↑ Back to docs](wolfssh_c_docs.md)

### `implementation`

```
  bool block; /* we store the status and use that to provide a ssh_getsock()
                 implementation */
  do {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](wolfssh_c_docs.md)

### `infilesize`

```
        /* now, decrease the size of the read */
        if(data->state.infilesize > 0) {
          data->state.infilesize -= data->state.resume_from;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `infof`

```
  if(sshc->state != nowstate) {
    infof(data, "wolfssh %p state change from %s to %s",
          (void *)sshc, names[sshc->state], names[nowstate]);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `initialize`

```

  /* initialize per-handle data if not already */
  if(!data->req.p.ssh)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `input`

```
      if(data->state.resume_from > 0) {
        /* Let's read off the proper amount of bytes from the input. */
        int seekerr = CURL_SEEKFUNC_OK...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](wolfssh_c_docs.md)


## K

### `KEEP_RECV`

```
  if(rc == WS_WANT_READ) {
    conn->waitfor = KEEP_RECV;
    *err = CURLE_AGAIN;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `KEEP_SEND`

```
  else if(rc == WS_WANT_WRITE) {
    conn->waitfor = KEEP_SEND;
    *err = CURLE_AGAIN;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `keepon`

```

      /* not set by Curl_xfer_setup to preserve keepon bits */
      conn->sockfd = conn->writesockfd;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `known`

```
  (void)data;
  (void)sockindex; /* we only support SCP on the fixed known primary socket */
  (void)mem;
```

[↑ Back to docs](wolfssh_c_docs.md)


## L

### `LIBWOLFSSH_VERSION_STRING`

```
{
  (void)msnprintf(buffer, buflen, "wolfssh/%s", LIBWOLFSSH_VERSION_STRING);
}
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Let`

```
      if(data->state.resume_from > 0) {
        /* Let's read off the proper amount of bytes from the input. */
        int seekerr = CURL_SEEKFUNC_OK...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `later`

```
      else {
        /* store this original bitmask setup to use later on if we cannot
           figure out a "real" bitmask */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `left`

```
    bool block;
    timediff_t left = 1000;
    struct curltime now = Curl_now();
```

[↑ Back to docs](wolfssh_c_docs.md)

### `len`

```
static ssize_t wscp_send(struct Curl_easy *data, int sockindex,
                         const void *mem, size_t len, CURLcode *err)
{
```

[↑ Back to docs](wolfssh_c_docs.md)

### `libssh2`

```
        /* we want to use the _sending_ function even when the socket turns
           out readable as the underlying libssh2 sftp send function will ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](wolfssh_c_docs.md)

### `limits`

```

#include <limits.h>

```

[↑ Back to docs](wolfssh_c_docs.md)

### `line`

```
        while(name) {
          char *line = aprintf("%s\n",
                               data->set.list_only ?
```

[↑ Back to docs](wolfssh_c_docs.md)

### `list_only`

```
          char *line = aprintf("%s\n",
                               data->set.list_only ?
                               name->fName : name->lName);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `listing`

```
      else
        rc = WS_SUCCESS; /* directory listing */
      if(rc == WS_WANT_READ) {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `lists`

```

  /* a precaution to make sure the lists are in sync */
  DEBUGASSERT(sizeof(names)/sizeof(names[0]) == SSH_LAST);
```

[↑ Back to docs](wolfssh_c_docs.md)


## M

### `machine`

```
/*
 * SSH State machine related code
 */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `make`

```

  /* a precaution to make sure the lists are in sync */
  DEBUGASSERT(sizeof(names)/sizeof(names[0]) == SSH_LAST);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `maxdownload`

```
        data->req.size = -1;
        data->req.maxdownload = -1;
        Curl_pgrsSetDownloadSize(data, -1);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](wolfssh_c_docs.md)

### `meaning`

```
 * blocking and without reaching the end. The data the pointer 'block' points
 * to will be set to TRUE if the wolfssh function returns EAGAIN meaning...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `mem`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](wolfssh_c_docs.md)

### `memset`

```

      memset(&createattrs, 0, sizeof(createattrs));
      createattrs.per = (word32)data->set.new_file_perms;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](wolfssh_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](wolfssh_c_docs.md)

### `move`

```
        /* since we do not really wait for anything at this point, we want the
           state machine to move on as soon as possible so we set a ver...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `msnprintf`

```
{
  (void)msnprintf(buffer, buflen, "wolfssh/%s", LIBWOLFSSH_VERSION_STRING);
}
```

[↑ Back to docs](wolfssh_c_docs.md)

### `multi`

```
#include "select.h"
#include "multiif.h"
#include "warnless.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `multiif`

```
#include "select.h"
#include "multiif.h"
#include "warnless.h"
```

[↑ Back to docs](wolfssh_c_docs.md)


## N

### `NULL`

```
  wscp_done,                            /* done */
  ZERO_NULL,                            /* do_more */
  wssh_connect,                         /* co...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `name`

```
  /* for debug purposes */
  static const char * const names[] = {
    "SSH_STOP",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `names`

```
  /* for debug purposes */
  static const char * const names[] = {
    "SSH_STOP",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `need`

```

      /* If we have a restart point then we need to seek to the correct
         position. */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `never`

```
      if(result) {
        /* this should never occur; the close state should be entered
           at the time the error occurs */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `new_file_perms`

```
      memset(&createattrs, 0, sizeof(createattrs));
      createattrs.per = (word32)data->set.new_file_perms;
      sshc->handleSz = sizeof(sshc->hand...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `next`

```
          }
          name = name->next;
        }
```

[↑ Back to docs](wolfssh_c_docs.md)

### `no_body`

```
      Curl_pgrsSetDownloadSize(data, -1);
      if(data->req.no_body) {
        state(data, SSH_STOP);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `nonexisting`

```
      if(data->set.remote_append)
        /* Try to open for append, but create if nonexisting */
        flags = WOLFSSH_FXF_WRITE|WOLFSSH_FXF_CREAT|...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `normal`

```
      else
        /* Clear file before writing (normal behavior) */
        flags = WOLFSSH_FXF_WRITE|WOLFSSH_FXF_CREAT|WOLFSSH_FXF_TRUNC;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `not`

```

  /* initialize per-handle data if not already */
  if(!data->req.p.ssh)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `now`

```
/* This is the ONLY way to change SSH state! */
static void state(struct Curl_easy *data, sshstate nowstate)
{
```

[↑ Back to docs](wolfssh_c_docs.md)

### `nowstate`

```
/* This is the ONLY way to change SSH state! */
static void state(struct Curl_easy *data, sshstate nowstate)
{
```

[↑ Back to docs](wolfssh_c_docs.md)

### `nread`

```
{
  ssize_t nread = 0;
  (void)data;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `number`

```

/* return number of sent bytes */
static ssize_t wsftp_send(struct Curl_easy *data, int sockindex,
```

[↑ Back to docs](wolfssh_c_docs.md)

### `nwrite`

```
{
  ssize_t nwrite = 0;
  (void)data;
```

[↑ Back to docs](wolfssh_c_docs.md)


## O

### `ONLY`

```
 */
/* This is the ONLY way to change SSH state! */
static void state(struct Curl_easy *data, sshstate nowstate)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Operation`

```
      if(left < 0) {
        failf(data, "Operation timed out");
        return CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `occur`

```
      if(result) {
        /* this should never occur; the close state should be entered
           at the time the error occurs */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `occurs`

```
        /* this should never occur; the close state should be entered
           at the time the error occurs */
        state(data, SSH_SFTP_CLOSE);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `off`

```
#include "curl_path.h"
#include "strtoofft.h"
#include "transfer.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `offset`

```
  struct ssh_conn *sshc = &conn->proto.sshc;
  word32 offset[2];
  int rc;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `only`

```
  (void)data;
  (void)sockindex; /* we only support SCP on the fixed known primary socket */
  (void)mem;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `open`

```
      if(data->set.remote_append)
        /* Try to open for append, but create if nonexisting */
        flags = WOLFSSH_FXF_WRITE|WOLFSSH_FXF_CREAT|...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](wolfssh_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `orig_waitfor`

```
           figure out a "real" bitmask */
        sshc->orig_waitfor = data->req.keepon;

```

[↑ Back to docs](wolfssh_c_docs.md)

### `original`

```
      else {
        /* store this original bitmask setup to use later on if we cannot
           figure out a "real" bitmask */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `origname`

```
      else if(name && (rc == WS_SUCCESS)) {
        WS_SFTPNAME *origname = name;
        result = CURLE_OK;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `out`

```
/*
 * wssh_statemach_act() runs the SSH state machine as far as it can without
 * blocking and without reaching the end. The data the pointer 'block' ...
```

[↑ Back to docs](wolfssh_c_docs.md)


## P

### `PASSWORD`

```
  DEBUGF(infof(data, "wolfssh callback: type %s",
               authtype == WOLFSSH_USERAUTH_PASSWORD ? "PASSWORD" :
               "PUBLICCKEY"));
```

[↑ Back to docs](wolfssh_c_docs.md)

### `PORT_SSH`

```
  ZERO_NULL,                            /* attach connection */
  PORT_SSH,                             /* defport */
  CURLPROTO_SCP,                ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `PROTOPT_CLOSEACTION`

```
  CURLPROTO_SCP,                        /* protocol */
  PROTOPT_DIRLOCK | PROTOPT_CLOSEACTION
  | PROTOPT_NOURLQUERY                  /* flags */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `PROTOPT_DIRLOCK`

```
  CURLPROTO_SCP,                        /* protocol */
  PROTOPT_DIRLOCK | PROTOPT_CLOSEACTION
  | PROTOPT_NOURLQUERY                  /* flags */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `PROTOPT_NOURLQUERY`

```
  PROTOPT_DIRLOCK | PROTOPT_CLOSEACTION
  | PROTOPT_NOURLQUERY                  /* flags */
};
```

[↑ Back to docs](wolfssh_c_docs.md)

### `PUBLICCKEY`

```
               authtype == WOLFSSH_USERAUTH_PASSWORD ? "PASSWORD" :
               "PUBLICCKEY"));
  if(authtype == WOLFSSH_USERAUTH_PASSWORD) {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `passed`

```
        if(seekerr != CURL_SEEKFUNC_OK) {
          curl_off_t passed = 0;

```

[↑ Back to docs](wolfssh_c_docs.md)

### `passwd`

```
  if(authtype == WOLFSSH_USERAUTH_PASSWORD) {
    authdata->sf.password.password = (byte *)data->conn->passwd;
    authdata->sf.password.passwordSz = ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `password`

```
  if(authtype == WOLFSSH_USERAUTH_PASSWORD) {
    authdata->sf.password.password = (byte *)data->conn->passwd;
    authdata->sf.password.passwordSz = ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `path`

```
#include "progress.h"
#include "curl_path.h"
#include "strtoofft.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `perform_getsock`

```
  ZERO_NULL,                            /* domore_getsock */
  wssh_getsock,                         /* perform_getsock */
  wscp_disconnect,         ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `persistent`

```

  /* We default to persistent connections. We set this already in this connect
     function to make the reuse checks properly be able to check this ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `phase`

```
static CURLcode wscp_doing(struct Curl_easy *data,
                           bool *dophase_done);
static CURLcode wscp_disconnect(struct Curl_easy *d...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `point`

```
 * wssh_statemach_act() runs the SSH state machine as far as it can without
 * blocking and without reaching the end. The data the pointer 'block' poi...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `pointer`

```
 * wssh_statemach_act() runs the SSH state machine as far as it can without
 * blocking and without reaching the end. The data the pointer 'block' poi...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `points`

```
 * wssh_statemach_act() runs the SSH state machine as far as it can without
 * blocking and without reaching the end. The data the pointer 'block' poi...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `position`

```
      else if(data->state.resume_from > 0)
        /* If we have restart position then open for append */
        flags = WOLFSSH_FXF_WRITE|WOLFSSH_FX...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `possible`

```
        /* since we do not really wait for anything at this point, we want the
           state machine to move on as soon as possible so we set a ver...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `precaution`

```

  /* a precaution to make sure the lists are in sync */
  DEBUGASSERT(sizeof(names)/sizeof(names[0]) == SSH_LAST);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `premature`

```
static CURLcode wscp_done(struct Curl_easy *data,
                          CURLcode, bool premature);
static CURLcode wscp_doing(struct Curl_easy *da...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `preserve`

```

      /* not set by Curl_xfer_setup to preserve keepon bits */
      conn->sockfd = conn->writesockfd;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `primary`

```
  (void)data;
  (void)sockindex; /* we only support SCP on the fixed known primary socket */
  (void)mem;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `progress`

```
#include "sendf.h"
#include "progress.h"
#include "curl_path.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `proper`

```
  /* We default to persistent connections. We set this already in this connect
     function to make the reuse checks properly be able to check this b...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `properly`

```
  /* We default to persistent connections. We set this already in this connect
     function to make the reuse checks properly be able to check this b...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `proto`

```
/*
 * SCP protocol handler.
 */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `proto_getsock`

```
  wscp_doing,                           /* doing */
  wssh_getsock,                         /* proto_getsock */
  wssh_getsock,                       ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `protocol`

```
/*
 * SCP protocol handler.
 */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `protocols`

```
/*
 * The DO function is generic for both protocols.
 */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `provide`

```
  CURLcode result = CURLE_OK;
  bool block; /* we store the status and use that to provide a ssh_getsock()
                 implementation */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](wolfssh_c_docs.md)

### `purposes`

```
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
  static const char * const names[] = {
```

[↑ Back to docs](wolfssh_c_docs.md)


## Q

### `QUIT`

```
    "SSH_SESSION_FREE",
    "QUIT"
  };
```

[↑ Back to docs](wolfssh_c_docs.md)

### `quote`

```

      if(data->set.quote) {
        infof(data, "Sending quote commands");
```

[↑ Back to docs](wolfssh_c_docs.md)

### `quote_item`

```
        infof(data, "Sending quote commands");
        sshc->quote_item = data->set.quote;
        state(data, SSH_SFTP_QUOTE);
```

[↑ Back to docs](wolfssh_c_docs.md)


## R

### `Return`

```
/*
 * Return number of received (decrypted) bytes
 * or <0 on error
```

[↑ Back to docs](wolfssh_c_docs.md)

### `range`

```

      /* We cannot seek with wolfSSH so resuming and range requests are not
         possible */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `reaching`

```
 * wssh_statemach_act() runs the SSH state machine as far as it can without
 * blocking and without reaching the end. The data the pointer 'block' poi...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `read`

```
{
  ssize_t nread = 0;
  (void)data;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `readable`

```
        /* we want to use the _sending_ function even when the socket turns
           out readable as the underlying libssh2 sftp send function will ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `readthisamountnow`

```
            char scratch[4*1024];
            size_t readthisamountnow =
              (data->state.resume_from - passed >
```

[↑ Back to docs](wolfssh_c_docs.md)

### `ready`

```

  /* initialize per-handle data if not already */
  if(!data->req.p.ssh)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `real`

```
      }
      failf(data, "wolfssh SFTP realpath %d", rc);
      return CURLE_SSH;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `really`

```

        /* since we do not really wait for anything at this point, we want the
           state machine to move on as soon as possible so we set a ve...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `realpath`

```
      }
      failf(data, "wolfssh SFTP realpath %d", rc);
      return CURLE_SSH;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `recv`

```

static ssize_t wscp_recv(struct Curl_easy *data, int sockindex,
                         char *mem, size_t len, CURLcode *err)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `related`

```
/*
 * SSH State machine related code
 */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `remote_append`

```

      if(data->set.remote_append)
        /* Try to open for append, but create if nonexisting */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `repeatedly`

```

/* called repeatedly until done from multi.c */
static CURLcode wssh_multi_statemach(struct Curl_easy *data, bool *done)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `req`

```

  data->req.p.ssh = ssh = calloc(1, sizeof(struct SSHPROTO));
  if(!ssh)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `requests`

```

      /* We cannot seek with wolfSSH so resuming and range requests are not
         possible */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `reset`

```
  data->req.size = -1; /* make sure this is unknown at this point */
  sshc->actualcode = CURLE_OK; /* reset error code */
  sshc->secondCreateDirs = ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `restart`

```
      else if(data->state.resume_from > 0)
        /* If we have restart position then open for append */
        flags = WOLFSSH_FXF_WRITE|WOLFSSH_FX...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_OK;
  struct connectdata *conn = data->conn;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `resume_from`

```
      WS_SFTP_FILEATRB createattrs;
      if(data->state.resume_from) {
        WS_SFTP_FILEATRB attrs;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `resuming`

```

      /* We cannot seek with wolfSSH so resuming and range requests are not
         possible */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `return`

```

  return nwrite;
}
```

[↑ Back to docs](wolfssh_c_docs.md)

### `returned`

```
  if(rc < 0) {
    failf(data, "wolfSSH_SFTP_SendWritePacket returned %d", rc);
    return -1;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `returns`

```
 * blocking and without reaching the end. The data the pointer 'block' points
 * to will be set to TRUE if the wolfssh function returns EAGAIN meaning...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `reuse`

```
  /* We default to persistent connections. We set this already in this connect
     function to make the reuse checks properly be able to check this b...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `run`

```
/*
 * wssh_statemach_act() runs the SSH state machine as far as it can without
 * blocking and without reaching the end. The data the pointer 'block' ...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `runs`

```
/*
 * wssh_statemach_act() runs the SSH state machine as far as it can without
 * blocking and without reaching the end. The data the pointer 'block' ...
```

[↑ Back to docs](wolfssh_c_docs.md)


## S

### `SCP`

```
/*
 * SCP protocol handler.
 */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SEEK_SET`

```
          seekerr = data->set.seek_func(data->set.seek_client,
                                        data->state.resume_from, SEEK_SET);
          C...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SFTP`

```
/*
 * SFTP protocol handler.
 */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH`

```

#ifdef USE_WOLFSSH

```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSHPROTO`

```
{
  struct SSHPROTO *ssh;
  (void)conn;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_AUTHLIST`

```
    "SSH_HOSTKEY",
    "SSH_AUTHLIST",
    "SSH_AUTH_PKEY_INIT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_AUTH_AGENT`

```
    "SSH_AUTH_PASS",
    "SSH_AUTH_AGENT_INIT",
    "SSH_AUTH_AGENT_LIST",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_AUTH_AGENT_INIT`

```
    "SSH_AUTH_PASS",
    "SSH_AUTH_AGENT_INIT",
    "SSH_AUTH_AGENT_LIST",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_AUTH_AGENT_LIST`

```
    "SSH_AUTH_AGENT_INIT",
    "SSH_AUTH_AGENT_LIST",
    "SSH_AUTH_AGENT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_AUTH_DONE`

```
    "SSH_AUTH_GSSAPI",
    "SSH_AUTH_DONE",
    "SSH_SFTP_INIT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_AUTH_GSSAPI`

```
    "SSH_AUTH_KEY",
    "SSH_AUTH_GSSAPI",
    "SSH_AUTH_DONE",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_AUTH_HOST`

```
    "SSH_AUTH_AGENT",
    "SSH_AUTH_HOST_INIT",
    "SSH_AUTH_HOST",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_AUTH_HOST_INIT`

```
    "SSH_AUTH_AGENT",
    "SSH_AUTH_HOST_INIT",
    "SSH_AUTH_HOST",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_AUTH_KEY`

```
    "SSH_AUTH_HOST",
    "SSH_AUTH_KEY_INIT",
    "SSH_AUTH_KEY",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_AUTH_KEY_INIT`

```
    "SSH_AUTH_HOST",
    "SSH_AUTH_KEY_INIT",
    "SSH_AUTH_KEY",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_AUTH_PASS`

```
    "SSH_AUTH_PKEY",
    "SSH_AUTH_PASS_INIT",
    "SSH_AUTH_PASS",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_AUTH_PASS_INIT`

```
    "SSH_AUTH_PKEY",
    "SSH_AUTH_PASS_INIT",
    "SSH_AUTH_PASS",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_AUTH_PKEY`

```
    "SSH_AUTHLIST",
    "SSH_AUTH_PKEY_INIT",
    "SSH_AUTH_PKEY",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_AUTH_PKEY_INIT`

```
    "SSH_AUTHLIST",
    "SSH_AUTH_PKEY_INIT",
    "SSH_AUTH_PKEY",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_HOSTKEY`

```
    "SSH_S_STARTUP",
    "SSH_HOSTKEY",
    "SSH_AUTHLIST",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_INIT`

```
    "SSH_STOP",
    "SSH_INIT",
    "SSH_S_STARTUP",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_LAST`

```
  /* a precaution to make sure the lists are in sync */
  DEBUGASSERT(sizeof(names)/sizeof(names[0]) == SSH_LAST);

```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SCP_CHANNEL_FREE`

```
    "SSH_SCP_WAIT_CLOSE",
    "SSH_SCP_CHANNEL_FREE",
    "SSH_SESSION_DISCONNECT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SCP_DONE`

```
    "SSH_SCP_DOWNLOAD",
    "SSH_SCP_DONE",
    "SSH_SCP_SEND_EOF",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SCP_DOWNLOAD`

```
    "SSH_SCP_UPLOAD_INIT",
    "SSH_SCP_DOWNLOAD_INIT",
    "SSH_SCP_DOWNLOAD",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SCP_DOWNLOAD_INIT`

```
    "SSH_SCP_UPLOAD_INIT",
    "SSH_SCP_DOWNLOAD_INIT",
    "SSH_SCP_DOWNLOAD",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SCP_SEND_EOF`

```
    "SSH_SCP_DONE",
    "SSH_SCP_SEND_EOF",
    "SSH_SCP_WAIT_EOF",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SCP_TRANS_INIT`

```
    "SSH_SFTP_SHUTDOWN",
    "SSH_SCP_TRANS_INIT",
    "SSH_SCP_UPLOAD_INIT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SCP_UPLOAD_INIT`

```
    "SSH_SCP_TRANS_INIT",
    "SSH_SCP_UPLOAD_INIT",
    "SSH_SCP_DOWNLOAD_INIT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SCP_WAIT_CLOSE`

```
    "SSH_SCP_WAIT_EOF",
    "SSH_SCP_WAIT_CLOSE",
    "SSH_SCP_CHANNEL_FREE",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SCP_WAIT_EOF`

```
    "SSH_SCP_SEND_EOF",
    "SSH_SCP_WAIT_EOF",
    "SSH_SCP_WAIT_CLOSE",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SESSION_DISCONNECT`

```
    "SSH_SCP_CHANNEL_FREE",
    "SSH_SESSION_DISCONNECT",
    "SSH_SESSION_FREE",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SESSION_FREE`

```
    "SSH_SESSION_DISCONNECT",
    "SSH_SESSION_FREE",
    "QUIT"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_CLOSE`

```
    "SSH_SFTP_DOWNLOAD_STAT",
    "SSH_SFTP_CLOSE",
    "SSH_SFTP_SHUTDOWN",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_CREATE_DIRS`

```
    "SSH_SFTP_UPLOAD_INIT",
    "SSH_SFTP_CREATE_DIRS_INIT",
    "SSH_SFTP_CREATE_DIRS",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_CREATE_DIRS_INIT`

```
    "SSH_SFTP_UPLOAD_INIT",
    "SSH_SFTP_CREATE_DIRS_INIT",
    "SSH_SFTP_CREATE_DIRS",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_CREATE_DIRS_MKDIR`

```
    "SSH_SFTP_CREATE_DIRS",
    "SSH_SFTP_CREATE_DIRS_MKDIR",
    "SSH_SFTP_READDIR_INIT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_DOWNLOAD_INIT`

```
    "SSH_SFTP_READDIR_DONE",
    "SSH_SFTP_DOWNLOAD_INIT",
    "SSH_SFTP_DOWNLOAD_STAT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_DOWNLOAD_STAT`

```
    "SSH_SFTP_DOWNLOAD_INIT",
    "SSH_SFTP_DOWNLOAD_STAT",
    "SSH_SFTP_CLOSE",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_FILETIME`

```
    "SSH_SFTP_GETINFO",
    "SSH_SFTP_FILETIME",
    "SSH_SFTP_TRANS_INIT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_GETINFO`

```
    "SSH_SFTP_QUOTE_STATVFS",
    "SSH_SFTP_GETINFO",
    "SSH_SFTP_FILETIME",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_INIT`

```
    "SSH_AUTH_DONE",
    "SSH_SFTP_INIT",
    "SSH_SFTP_REALPATH",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_NEXT_QUOTE`

```
    "SSH_SFTP_QUOTE",
    "SSH_SFTP_NEXT_QUOTE",
    "SSH_SFTP_QUOTE_STAT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_POSTQUOTE_INIT`

```
    "SSH_SFTP_QUOTE_INIT",
    "SSH_SFTP_POSTQUOTE_INIT",
    "SSH_SFTP_QUOTE",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_QUOTE`

```
    "SSH_SFTP_REALPATH",
    "SSH_SFTP_QUOTE_INIT",
    "SSH_SFTP_POSTQUOTE_INIT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_QUOTE_INIT`

```
    "SSH_SFTP_REALPATH",
    "SSH_SFTP_QUOTE_INIT",
    "SSH_SFTP_POSTQUOTE_INIT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_QUOTE_MKDIR`

```
    "SSH_SFTP_QUOTE_SYMLINK",
    "SSH_SFTP_QUOTE_MKDIR",
    "SSH_SFTP_QUOTE_RENAME",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_QUOTE_RENAME`

```
    "SSH_SFTP_QUOTE_MKDIR",
    "SSH_SFTP_QUOTE_RENAME",
    "SSH_SFTP_QUOTE_RMDIR",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_QUOTE_RMDIR`

```
    "SSH_SFTP_QUOTE_RENAME",
    "SSH_SFTP_QUOTE_RMDIR",
    "SSH_SFTP_QUOTE_UNLINK",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_QUOTE_SETSTAT`

```
    "SSH_SFTP_QUOTE_STAT",
    "SSH_SFTP_QUOTE_SETSTAT",
    "SSH_SFTP_QUOTE_SYMLINK",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_QUOTE_STAT`

```
    "SSH_SFTP_NEXT_QUOTE",
    "SSH_SFTP_QUOTE_STAT",
    "SSH_SFTP_QUOTE_SETSTAT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_QUOTE_STATVFS`

```
    "SSH_SFTP_QUOTE_UNLINK",
    "SSH_SFTP_QUOTE_STATVFS",
    "SSH_SFTP_GETINFO",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_QUOTE_SYMLINK`

```
    "SSH_SFTP_QUOTE_SETSTAT",
    "SSH_SFTP_QUOTE_SYMLINK",
    "SSH_SFTP_QUOTE_MKDIR",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_QUOTE_UNLINK`

```
    "SSH_SFTP_QUOTE_RMDIR",
    "SSH_SFTP_QUOTE_UNLINK",
    "SSH_SFTP_QUOTE_STATVFS",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_READDIR`

```
    "SSH_SFTP_CREATE_DIRS_MKDIR",
    "SSH_SFTP_READDIR_INIT",
    "SSH_SFTP_READDIR",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_READDIR_BOTTOM`

```
    "SSH_SFTP_READDIR_LINK",
    "SSH_SFTP_READDIR_BOTTOM",
    "SSH_SFTP_READDIR_DONE",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_READDIR_DONE`

```
    "SSH_SFTP_READDIR_BOTTOM",
    "SSH_SFTP_READDIR_DONE",
    "SSH_SFTP_DOWNLOAD_INIT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_READDIR_INIT`

```
    "SSH_SFTP_CREATE_DIRS_MKDIR",
    "SSH_SFTP_READDIR_INIT",
    "SSH_SFTP_READDIR",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_READDIR_LINK`

```
    "SSH_SFTP_READDIR",
    "SSH_SFTP_READDIR_LINK",
    "SSH_SFTP_READDIR_BOTTOM",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_REALPATH`

```
    "SSH_SFTP_INIT",
    "SSH_SFTP_REALPATH",
    "SSH_SFTP_QUOTE_INIT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_SHUTDOWN`

```
    "SSH_SFTP_CLOSE",
    "SSH_SFTP_SHUTDOWN",
    "SSH_SCP_TRANS_INIT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_TRANS_INIT`

```
    "SSH_SFTP_FILETIME",
    "SSH_SFTP_TRANS_INIT",
    "SSH_SFTP_UPLOAD_INIT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_SFTP_UPLOAD_INIT`

```
    "SSH_SFTP_TRANS_INIT",
    "SSH_SFTP_UPLOAD_INIT",
    "SSH_SFTP_CREATE_DIRS_INIT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_STOP`

```
  static const char * const names[] = {
    "SSH_STOP",
    "SSH_INIT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `SSH_S_STARTUP`

```
    "SSH_INIT",
    "SSH_S_STARTUP",
    "SSH_HOSTKEY",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `STAT`

```
    "SSH_SFTP_NEXT_QUOTE",
    "SSH_SFTP_QUOTE_STAT",
    "SSH_SFTP_QUOTE_SETSTAT",
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Sending`

```
      if(data->set.quote) {
        infof(data, "Sending quote commands");
        sshc->quote_item = data->set.quote;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Setup`

```

      /* Setup the actual download */
      if(data->req.size == 0) {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `State`

```
/*
 * SSH State machine related code
 */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](wolfssh_c_docs.md)

### `says`

```
    if(*done) {
      DEBUGF(infof(data, "wssh_statemach_act says DONE"));
    }
```

[↑ Back to docs](wolfssh_c_docs.md)

### `scheme`

```
const struct Curl_handler Curl_handler_scp = {
  "SCP",                                /* scheme */
  wssh_setup_connection,                /* setup_c...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `scratch`

```
          do {
            char scratch[4*1024];
            size_t readthisamountnow =
```

[↑ Back to docs](wolfssh_c_docs.md)

### `seek`

```

      /* If we have a restart point then we need to seek to the correct
         position. */
```

[↑ Back to docs](wolfssh_c_docs.md)

### `seek_client`

```
          Curl_set_in_callback(data, true);
          seekerr = data->set.seek_func(data->set.seek_client,
                                        dat...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `seek_func`

```
        int seekerr = CURL_SEEKFUNC_OK;
        if(data->set.seek_func) {
          Curl_set_in_callback(data, true);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `seekerr`

```
        /* Let's read off the proper amount of bytes from the input. */
        int seekerr = CURL_SEEKFUNC_OK;
        if(data->set.seek_func) {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `select`

```
#include "speedcheck.h"
#include "select.h"
#include "multiif.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `select_bits`

```
           with both accordingly */
        data->state.select_bits = CURL_CSELECT_OUT;

```

[↑ Back to docs](wolfssh_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](wolfssh_c_docs.md)

### `send`

```
#include "connect.h"
#include "sendf.h"
#include "progress.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `sendf`

```
#include "connect.h"
#include "sendf.h"
#include "progress.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `sent`

```

/* return number of sent bytes */
static ssize_t wsftp_send(struct Curl_easy *data, int sockindex,
```

[↑ Back to docs](wolfssh_c_docs.md)

### `session`

```

  rc = wolfSSH_SFTP_SendWritePacket(sshc->ssh_session, sshc->handle,
                                    sshc->handleSz,
```

[↑ Back to docs](wolfssh_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](wolfssh_c_docs.md)

### `setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](wolfssh_c_docs.md)

### `setup_connection`

```
                        curl_socket_t *sock);
static CURLcode wssh_setup_connection(struct Curl_easy *data,
                                      stru...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `sftp`

```
#include <wolfssh/ssh.h>
#include <wolfssh/wolfsftp.h>
#include "urldata.h"
```

[↑ Back to docs](wolfssh_c_docs.md)

### `sftp_scp`

```
  struct ssh_conn *sshc = &conn->proto.sshc;
  struct SSHPROTO *sftp_scp = data->req.p.ssh;
  WS_SFTPNAME *name;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `short`

```
        /* since we do not really wait for anything at this point, we want the
           state machine to move on as soon as possible so we set a ver...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `since`

```

        /* since we do not really wait for anything at this point, we want the
           state machine to move on as soon as possible so we set a ve...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `size`

```
  /* a precaution to make sure the lists are in sync */
  DEBUGASSERT(sizeof(names)/sizeof(names[0]) == SSH_LAST);

```

[↑ Back to docs](wolfssh_c_docs.md)

### `size_t`

```

static ssize_t wscp_send(struct Curl_easy *data, int sockindex,
                         const void *mem, size_t len, CURLcode *err)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `sizeof`

```
  /* a precaution to make sure the lists are in sync */
  DEBUGASSERT(sizeof(names)/sizeof(names[0]) == SSH_LAST);

```

[↑ Back to docs](wolfssh_c_docs.md)

### `sock`

```
                                 bool dead);
static int wssh_getsock(struct Curl_easy *data,
                        struct connectdata *conn,
```

[↑ Back to docs](wolfssh_c_docs.md)

### `socket`

```
                        struct connectdata *conn,
                        curl_socket_t *sock);
static CURLcode wssh_setup_connection(struct Curl_easy...
```

[↑ Back to docs](wolfssh_c_docs.md)


## T

### `TRUE`

```

  *done = TRUE;
  if(conn->handler->protocol & CURLPROTO_SCP)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](wolfssh_c_docs.md)

### `Try`

```
      if(data->set.remote_append)
        /* Try to open for append, but create if nonexisting */
        flags = WOLFSSH_FXF_WRITE|WOLFSSH_FXF_CREAT|...
```

[↑ Back to docs](wolfssh_c_docs.md)


## U

### `USE_WOLFSSH`

```

#ifdef USE_WOLFSSH

```

[↑ Back to docs](wolfssh_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](wolfssh_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](wolfssh_c_docs.md)

### `WOLFSSH_ENDPOINT_CLIENT`

```
  sshc = &conn->proto.sshc;
  sshc->ctx = wolfSSH_CTX_new(WOLFSSH_ENDPOINT_CLIENT, NULL);
  if(!sshc->ctx) {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `WOLFSSH_FXF_APPEND`

```
        /* Try to open for append, but create if nonexisting */
        flags = WOLFSSH_FXF_WRITE|WOLFSSH_FXF_CREAT|WOLFSSH_FXF_APPEND;
      else if(...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `WOLFSSH_FXF_CREAT`

```
        /* Try to open for append, but create if nonexisting */
        flags = WOLFSSH_FXF_WRITE|WOLFSSH_FXF_CREAT|WOLFSSH_FXF_APPEND;
      else if(...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `WOLFSSH_FXF_READ`

```
      rc = wolfSSH_SFTP_Open(sshc->ssh_session, sftp_scp->path,
                             WOLFSSH_FXF_READ, NULL,
                             sshc...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `WOLFSSH_FXF_TRUNC`

```
        /* Clear file before writing (normal behavior) */
        flags = WOLFSSH_FXF_WRITE|WOLFSSH_FXF_CREAT|WOLFSSH_FXF_TRUNC;

```

[↑ Back to docs](wolfssh_c_docs.md)

### `WOLFSSH_FXF_WRITE`

```
        /* Try to open for append, but create if nonexisting */
        flags = WOLFSSH_FXF_WRITE|WOLFSSH_FXF_CREAT|WOLFSSH_FXF_APPEND;
      else if(...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `WOLFSSH_USERAUTH_PASSWORD`

```
  DEBUGF(infof(data, "wolfssh callback: type %s",
               authtype == WOLFSSH_USERAUTH_PASSWORD ? "PASSWORD" :
               "PUBLICCKEY"));
```

[↑ Back to docs](wolfssh_c_docs.md)

### `WS_FATAL_ERROR`

```

  if(rc == WS_FATAL_ERROR)
    rc = wolfSSH_get_error(sshc->ssh_session);
```

[↑ Back to docs](wolfssh_c_docs.md)

### `WS_SFTPNAME`

```
  struct SSHPROTO *sftp_scp = data->req.p.ssh;
  WS_SFTPNAME *name;
  int rc = 0;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `WS_SFTP_FILEATRB`

```
      word32 flags;
      WS_SFTP_FILEATRB createattrs;
      if(data->state.resume_from) {
```

[↑ Back to docs](wolfssh_c_docs.md)

### `WS_SUCCESS`

```
  rc = wolfSSH_SetUsername(sshc->ssh_session, conn->user);
  if(rc != WS_SUCCESS) {
    failf(data, "wolfSSH failed to set username");
```

[↑ Back to docs](wolfssh_c_docs.md)

### `WS_UserAuthData`

```
static int userauth(byte authtype,
                    WS_UserAuthData* authdata,
                    void *ctx)
```

[↑ Back to docs](wolfssh_c_docs.md)

### `WS_WANT_READ`

```
    rc = wolfSSH_get_error(sshc->ssh_session);
  if(rc == WS_WANT_READ) {
    conn->waitfor = KEEP_RECV;
```

[↑ Back to docs](wolfssh_c_docs.md)

### `WS_WANT_WRITE`

```
  }
  else if(rc == WS_WANT_WRITE) {
    conn->waitfor = KEEP_SEND;
```

[↑ Back to docs](wolfssh_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](wolfssh_c_docs.md)


## Z

### `ZERO_NULL`

```
  wscp_done,                            /* done */
  ZERO_NULL,                            /* do_more */
  wssh_connect,                         /* co...
```

[↑ Back to docs](wolfssh_c_docs.md)


## _

### `_receiving_`

```

      /* we want to use the _receiving_ function even when the socket turns
         out writableable as the underlying libssh2 recv function will de...
```

[↑ Back to docs](wolfssh_c_docs.md)

### `_sending_`

```

        /* we want to use the _sending_ function even when the socket turns
           out readable as the underlying libssh2 sftp send function will...
```

[↑ Back to docs](wolfssh_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
