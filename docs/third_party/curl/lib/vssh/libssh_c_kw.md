# Keywords Index: libssh.c

**Source:** `third_party/curl/lib/vssh/libssh.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](libssh_c_docs.md)

### `Abort`

```
        /*
         * Abort if failure was not that the dir already exists or the
         * permission was denied (creation might succeed further dow...
```

[↑ Back to docs](libssh_c_docs.md)

### `After`

```
      /* Check if nextstate is set and move .nextstate could be POSTQUOTE_INIT
         After nextstate is executed, the control should come back to
 ...
```

[↑ Back to docs](libssh_c_docs.md)

### `Andreas`

```
 * Authors: Nikos Mavrogiannopoulos, Tomas Mraz, Stanislav Zidek,
 *          Robert Kolcun, Andreas Schneider
 *
```

[↑ Back to docs](libssh_c_docs.md)

### `Attempt`

```
        Curl_safefree(sshc->quote_path2);
        failf(data, "Attempt to set SFTP stats failed: %s",
              ssh_get_error(sshc->ssh_session));
```

[↑ Back to docs](libssh_c_docs.md)

### `Authenticated`

```
          sshc->authed = TRUE;
          infof(data, "Authenticated with none");
          state(data, SSH_AUTH_DONE);
```

[↑ Back to docs](libssh_c_docs.md)

### `Authentication`

```
          state(data, SSH_AUTH_PKEY_INIT);
          infof(data, "Authentication using SSH public key file");
        }
```

[↑ Back to docs](libssh_c_docs.md)

### `Authors`

```
 *
 * Authors: Nikos Mavrogiannopoulos, Tomas Mraz, Stanislav Zidek,
 *          Robert Kolcun, Andreas Schneider
```

[↑ Back to docs](libssh_c_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](libssh_c_docs.md)

### `aborted`

```
    case SSH_SESSION_DISCONNECT:
      /* during weird times when we have been prematurely aborted, the channel
         is still alive when we reach ...
```

[↑ Back to docs](libssh_c_docs.md)

### `aborts`

```
              /* this checks for greater-than only to make sure that the
                 CURL_READFUNC_ABORT return code still aborts */
            ...
```

[↑ Back to docs](libssh_c_docs.md)

### `about`

```
        /* conn->sock[FIRSTSOCKET] is closed by ssh_disconnect behind our back,
           tell the connection to forget about it. This libssh
       ...
```

[↑ Back to docs](libssh_c_docs.md)

### `above`

```
 *    is returned by it.
 * 3. none of the above. We only accept if it is present on known hosts.
 *
```

[↑ Back to docs](libssh_c_docs.md)

### `abs`

```
        if(data->state.resume_from < 0) {
          /* We are supposed to download the last abs(from) bytes */
          if((curl_off_t)size < -data->...
```

[↑ Back to docs](libssh_c_docs.md)

### `accept`

```
 *    is returned by it.
 * 3. none of the above. We only accept if it is present on known hosts.
 *
```

[↑ Back to docs](libssh_c_docs.md)

### `acceptfail`

```
                        sshc->quote_attrs);
      if(rc && !sshc->acceptfail) {
        Curl_safefree(sshc->quote_path1);
```

[↑ Back to docs](libssh_c_docs.md)

### `according`

```
         out readable as the underlying libssh sftp send function will deal
         with both accordingly */
      data->state.select_bits = CURL_CSE...
```

[↑ Back to docs](libssh_c_docs.md)

### `accordingly`

```
         out readable as the underlying libssh sftp send function will deal
         with both accordingly */
      data->state.select_bits = CURL_CSE...
```

[↑ Back to docs](libssh_c_docs.md)

### `act`

```

    if(func) { /* use callback to determine action */
      rc = ssh_pki_export_pubkey_base64(pubkey, &found_base64);
```

[↑ Back to docs](libssh_c_docs.md)

### `action`

```

    if(func) { /* use callback to determine action */
      rc = ssh_pki_export_pubkey_base64(pubkey, &found_base64);
```

[↑ Back to docs](libssh_c_docs.md)

### `actions`

```
/* called by the multi interface to figure out what socket(s) to wait for and
   for what actions in the DO_DONE, PERFORM and WAITPERFORM states */
st...
```

[↑ Back to docs](libssh_c_docs.md)

### `actual`

```
    state(data, SSH_SESSION_DISCONNECT);        \
    sshc->actualcode = _r;                      \
    rc = SSH_ERROR;                             \
```

[↑ Back to docs](libssh_c_docs.md)

### `actualcode`

```
    state(data, SSH_SESSION_DISCONNECT);        \
    sshc->actualcode = _r;                      \
    rc = SSH_ERROR;                             \
```

[↑ Back to docs](libssh_c_docs.md)

### `actuallyread`

```

            size_t actuallyread =
              data->state.fread_func(scratch, 1,
```

[↑ Back to docs](libssh_c_docs.md)

### `added`

```
#if 0
  /* The following code is misleading, mostly added as wishful thinking
   * that libssh at some point will implement non-blocking ssh_scp_write...
```

[↑ Back to docs](libssh_c_docs.md)

### `after`

```
  /* we do not verify here, we do it at the state machine,
   * after connection */

```

[↑ Back to docs](libssh_c_docs.md)

### `again`

```
 * to will be set to TRUE if the libssh function returns SSH_AGAIN
 * meaning it wants to be called again when the socket is ready
 */
```

[↑ Back to docs](libssh_c_docs.md)

### `alive`

```
      /* during weird times when we have been prematurely aborted, the channel
         is still alive when we reach this state and we MUST kill the c...
```

[↑ Back to docs](libssh_c_docs.md)

### `all`

```
 *    hash (90s style auth, not sure we should have it here)
 * 2. data->set.ssh_keyfunc callback is set. Then we do trust on first
 *    use. We even...
```

[↑ Back to docs](libssh_c_docs.md)

### `allow`

```
/*
 * Curl_ssh_connect() gets called from Curl_protocol_connect() to allow us to
 * do protocol-specific actions at connect-time.
```

[↑ Back to docs](libssh_c_docs.md)

### `allowed`

```
  /* if a command starts with an asterisk, which a legal SFTP command never
     can, the command will be allowed to fail without it causing any
     ...
```

[↑ Back to docs](libssh_c_docs.md)

### `already`

```
        /*
         * Abort if failure was not that the dir already exists or the
         * permission was denied (creation might succeed further dow...
```

[↑ Back to docs](libssh_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](libssh_c_docs.md)

### `amount`

```
      if(data->state.resume_from > 0) {
        /* Let's read off the proper amount of bytes from the input. */
        if(data->set.seek_func) {
```

[↑ Back to docs](libssh_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](libssh_c_docs.md)

### `any`

```
    case SSH_SFTP_QUOTE:
      /* Send any quote commands */
      sftp_quote(data);
```

[↑ Back to docs](libssh_c_docs.md)

### `anything`

```

      /* since we do not really wait for anything at this point, we want the
         state machine to move on as soon as possible so we set a very s...
```

[↑ Back to docs](libssh_c_docs.md)

### `append`

```

      if(data->set.remote_append)
        /* Try to open for append, but create if nonexisting */
```

[↑ Back to docs](libssh_c_docs.md)

### `appropriate`

```
   * to the server. Instead, we scan for commands used by
   * OpenSSH's sftp program and call the appropriate libssh
   * functions.
```

[↑ Back to docs](libssh_c_docs.md)

### `aprintf`

```
        #endif
        char *tmp = aprintf("statvfs:\n"
                            "f_bsize: %" CURL_LIBSSH_VFS_SIZE_MASK "\n"
```

[↑ Back to docs](libssh_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](libssh_c_docs.md)

### `argument`

```
  /*
   * the arguments following the command must be separated from the
   * command with a space so we can check for it unconditionally
```

[↑ Back to docs](libssh_c_docs.md)

### `arguments`

```
  /*
   * the arguments following the command must be separated from the
   * command with a space so we can check for it unconditionally
```

[↑ Back to docs](libssh_c_docs.md)

### `around`

```
  if(ssh->ssh_session) {
    /* only if there is a session still around to use! */

```

[↑ Back to docs](libssh_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](libssh_c_docs.md)

### `asterisk`

```

  /* if a command starts with an asterisk, which a legal SFTP command never
     can, the command will be allowed to fail without it causing any
```

[↑ Back to docs](libssh_c_docs.md)

### `atime`

```
     strncasecompare(cmd, "chown ", 6) ||
     strncasecompare(cmd, "atime ", 6) ||
     strncasecompare(cmd, "mtime ", 6)) {
```

[↑ Back to docs](libssh_c_docs.md)

### `attach`

```
  ZERO_NULL,                    /* connection_check */
  ZERO_NULL,                    /* attach connection */
  PORT_SSH,                     /* defp...
```

[↑ Back to docs](libssh_c_docs.md)

### `attempt`

```
  sshc->actualcode = CURLE_OK;  /* reset error code */
  sshc->secondCreateDirs = 0;   /* reset the create dir attempt state
                         ...
```

[↑ Back to docs](libssh_c_docs.md)

### `attribute`

```
    {
      sftp_attributes attrs;

```

[↑ Back to docs](libssh_c_docs.md)

### `attributes`

```
    {
      sftp_attributes attrs;

```

[↑ Back to docs](libssh_c_docs.md)

### `attrs`

```
      rc = sftp_setstat(sshc->sftp_session, sshc->quote_path2,
                        sshc->quote_attrs);
      if(rc && !sshc->acceptfail) {
```

[↑ Back to docs](libssh_c_docs.md)

### `auth`

```
 * 1. data->set.str[STRING_SSH_HOST_PUBLIC_KEY_MD5] is set with an MD5
 *    hash (90s style auth, not sure we should have it here)
 * 2. data->set.ss...
```

[↑ Back to docs](libssh_c_docs.md)

### `auth_methods`

```
#define MOVE_TO_PASSWD_AUTH do {                        \
    if(sshc->auth_methods & SSH_AUTH_METHOD_PASSWORD) { \
      rc = SSH_OK;                ...
```

[↑ Back to docs](libssh_c_docs.md)

### `authed`

```
    case SSH_AUTHLIST:{
        sshc->authed = FALSE;

```

[↑ Back to docs](libssh_c_docs.md)

### `authenticated`

```
      /*
       * At this point we have an authenticated ssh session.
       */
```

[↑ Back to docs](libssh_c_docs.md)

### `authentication`

```
        if(sshc->auth_methods)
          infof(data, "SSH authentication methods available: %s%s%s%s",
                sshc->auth_methods & SSH_AUTH_M...
```

[↑ Back to docs](libssh_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](libssh_c_docs.md)

### `avoid`

```
  if(!status) {
    /* Post quote commands are executed after the SFTP_CLOSE state to avoid
       errors that could happen due to open file handles d...
```

[↑ Back to docs](libssh_c_docs.md)


## B

### `BLOCKING`

```

/* BLOCKING, but the function is using the state machine so the only reason
   this is still blocking is that the multi interface code has no support...
```

[↑ Back to docs](libssh_c_docs.md)

### `Bad`

```
            if(size < 0) {
              failf(data, "Bad file size (%" CURL_FORMAT_CURL_OFF_T ")", size);
              MOVE_TO_ERROR_STATE(CURLE_BAD...
```

[↑ Back to docs](libssh_c_docs.md)

### `back`

```
 *    hash (90s style auth, not sure we should have it here)
 * 2. data->set.ssh_keyfunc callback is set. Then we do trust on first
 *    use. We even...
```

[↑ Back to docs](libssh_c_docs.md)

### `backend`

```
         * we do not send the actual error; we return
         * the error the libssh2 backend is returning */
        break;
```

[↑ Back to docs](libssh_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](libssh_c_docs.md)

### `become`

```
      curl_socket_t fd_read = conn->sock[FIRSTSOCKET];
      /* wait for the socket to become ready */
      (void) Curl_socket_check(fd_read, CURL_SO...
```

[↑ Back to docs](libssh_c_docs.md)

### `been`

```
      /* during times we get here due to a broken transfer and then the
         sftp_handle might not have been taken down so make sure that is done
...
```

[↑ Back to docs](libssh_c_docs.md)

### `before`

```
      else
        /* Clear file before writing (normal behavior) */
        flags = O_WRONLY|O_CREAT|O_TRUNC;
```

[↑ Back to docs](libssh_c_docs.md)

### `behavior`

```
      else
        /* Clear file before writing (normal behavior) */
        flags = O_WRONLY|O_CREAT|O_TRUNC;
```

[↑ Back to docs](libssh_c_docs.md)

### `behind`

```
      if(!ssh_version(SSH_VERSION_INT(0, 10, 0))) {
        /* conn->sock[FIRSTSOCKET] is closed by ssh_disconnect behind our back,
           tell th...
```

[↑ Back to docs](libssh_c_docs.md)

### `between`

```
         we get the homedir here, we get the "workingpath" in the DO action
         since the homedir will remain the same between request but the
  ...
```

[↑ Back to docs](libssh_c_docs.md)

### `beyond`

```
            failf(data, "Offset (%"
                  CURL_FORMAT_CURL_OFF_T ") was beyond file size (%"
                  CURL_FORMAT_CURL_OFF_T ")",...
```

[↑ Back to docs](libssh_c_docs.md)

### `binary`

```
  /*
   * SFTP is a binary protocol, so we do not send text commands
   * to the server. Instead, we scan for commands used by
```

[↑ Back to docs](libssh_c_docs.md)

### `bit`

```

      /* not set by Curl_xfer_setup to preserve keepon bits */
      conn->sockfd = conn->writesockfd;
```

[↑ Back to docs](libssh_c_docs.md)

### `bitmap`

```
{
  int bitmap = GETSOCK_BLANK;
  (void)data;
```

[↑ Back to docs](libssh_c_docs.md)

### `bitmask`

```

      /* store this original bitmask setup to use later on if we cannot
         figure out a "real" bitmask */
```

[↑ Back to docs](libssh_c_docs.md)

### `bits`

```

      /* not set by Curl_xfer_setup to preserve keepon bits */
      conn->sockfd = conn->writesockfd;
```

[↑ Back to docs](libssh_c_docs.md)

### `block`

```
 * ssh_statemach_act() runs the SSH state machine as far as it can without
 * blocking and without reaching the end. The data the pointer 'block' poin...
```

[↑ Back to docs](libssh_c_docs.md)

### `blocking`

```
 * ssh_statemach_act() runs the SSH state machine as far as it can without
 * blocking and without reaching the end. The data the pointer 'block' poin...
```

[↑ Back to docs](libssh_c_docs.md)

### `bool`

```
/* Local functions: */
static CURLcode myssh_connect(struct Curl_easy *data, bool *done);
static CURLcode myssh_multi_statemach(struct Curl_easy *data...
```

[↑ Back to docs](libssh_c_docs.md)

### `both`

```
         out readable as the underlying libssh sftp send function will deal
         with both accordingly */
      data->state.select_bits = CURL_CSE...
```

[↑ Back to docs](libssh_c_docs.md)

### `break`

```
    default:
      break;
  }
```

[↑ Back to docs](libssh_c_docs.md)

### `broken`

```
    case SSH_SFTP_SHUTDOWN:
      /* during times we get here due to a broken transfer and then the
         sftp_handle might not have been taken dow...
```

[↑ Back to docs](libssh_c_docs.md)

### `buffer`

```
    int i;
    char md5buffer[33];
    const char *pubkey_md5 = data->set.str[STRING_SSH_HOST_PUBLIC_KEY_MD5];
```

[↑ Back to docs](libssh_c_docs.md)

### `buflen`

```

void Curl_ssh_version(char *buffer, size_t buflen)
{
```

[↑ Back to docs](libssh_c_docs.md)

### `bug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](libssh_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](libssh_c_docs.md)

### `bytecount`

```
    case SSH_SCP_DOWNLOAD:{
        curl_off_t bytecount;

```

[↑ Back to docs](libssh_c_docs.md)

### `bytes`

```
      if(data->state.resume_from > 0) {
        /* Let's read off the proper amount of bytes from the input. */
        if(data->set.seek_func) {
```

[↑ Back to docs](libssh_c_docs.md)


## C

### `CLIENTWRITE_BODY`

```
          }
          result = Curl_client_write(data, CLIENTWRITE_BODY,
                                     tmpLine, sshc->readdir_len + 1);
```

[↑ Back to docs](libssh_c_docs.md)

### `CLIENTWRITE_HEADER`

```

        result = Curl_client_write(data, CLIENTWRITE_HEADER, tmp, strlen(tmp));
        free(tmp);
```

[↑ Back to docs](libssh_c_docs.md)

### `CMD`

```

      /* Two choices, (1) private key was given on CMD,
       * (2) use the "default" keys. */
```

[↑ Back to docs](libssh_c_docs.md)

### `CONNECT`

```
    "SSH_SCP_CHANNEL_FREE",
    "SSH_SESSION_DISCONNECT",
    "SSH_SESSION_FREE",
```

[↑ Back to docs](libssh_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
      if(Curl_pgrsUpdate(data))
        return CURLE_ABORTED_BY_CALLBACK;

```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_AGAIN`

```
  if(rc == SSH_AGAIN) {
    *err = CURLE_AGAIN;
    return 0;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_BAD_DOWNLOAD_RESUME`

```
              failf(data, "Bad file size (%" CURL_FORMAT_CURL_OFF_T ")", size);
              MOVE_TO_ERROR_STATE(CURLE_BAD_DOWNLOAD_RESUME);
        ...
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
              ssh_get_error(sshc->ssh_session));
        MOVE_TO_ERROR_STATE(CURLE_COULDNT_CONNECT);
        break;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_FAILED_INIT`

```
        failf(data, "Failure establishing ssh session");
        MOVE_TO_ERROR_STATE(CURLE_FAILED_INIT);
        break;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_FTP_COULDNT_USE_REST`

```
            failf(data, "Could not seek stream");
            return CURLE_FTP_COULDNT_USE_REST;
          }
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
    else {                                              \
      MOVE_TO_ERROR_STATE(CURLE_LOGIN_DENIED);          \
    }                             ...
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_OK`

```
    case SSH_FX_OK:
      return CURLE_OK;

```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
        failf(data, "Operation timed out");
        return CURLE_OPERATION_TIMEDOUT;
      }
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
        if(!tmp) {
          result = CURLE_OUT_OF_MEMORY;
          state(data, SSH_SFTP_CLOSE);
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
      if(rc != SSH_OK) {
        MOVE_TO_ERROR_STATE(CURLE_PEER_FAILED_VERIFICATION);
        break;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_QUOTE_ERROR`

```
        sshc->nextstate = SSH_NO_STATE;
        sshc->actualcode = CURLE_QUOTE_ERROR;
        /* sshc->actualcode = sftp_error_to_CURLE(err);
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_RANGE_ERROR`

```
          if(from_t == CURL_OFFT_FLOW) {
            return CURLE_RANGE_ERROR;
          }
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_RECV_ERROR`

```
      if(conn->proto.sshc.sftp_file_index < 0) {
        *err = CURLE_RECV_ERROR;
        return -1;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_REMOTE_ACCESS_DENIED`

```
    case SSH_FX_WRITE_PROTECT:
      return CURLE_REMOTE_ACCESS_DENIED;

```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_REMOTE_FILE_EXISTS`

```
    case SSH_FX_FILE_ALREADY_EXISTS:
      return CURLE_REMOTE_FILE_EXISTS;

```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_REMOTE_FILE_NOT_FOUND`

```
    case SSH_FX_NO_SUCH_PATH:
      return CURLE_REMOTE_FILE_NOT_FOUND;

```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_SSH`

```

  return CURLE_SSH;
}
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLE_UPLOAD_FAILED`

```
          failf(data, "SCP requires a known file size for upload");
          sshc->actualcode = CURLE_UPLOAD_FAILED;
          MOVE_TO_ERROR_STATE(CU...
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLINFO_HEADER_IN`

```
    Curl_debug(data, CURLINFO_HEADER_OUT, (char *) "PWD\n", 4);
    Curl_debug(data, CURLINFO_HEADER_IN, tmp, strlen(tmp));

```

[↑ Back to docs](libssh_c_docs.md)

### `CURLINFO_HEADER_OUT`

```
    }
    Curl_debug(data, CURLINFO_HEADER_OUT, (char *) "PWD\n", 4);
    Curl_debug(data, CURLINFO_HEADER_IN, tmp, strlen(tmp));
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLKHMATCH_MISMATCH`

```
    default:
      keymatch = CURLKHMATCH_MISMATCH;
      break;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLKHMATCH_MISSING`

```
    case SSH_KNOWN_HOSTS_ERROR:
      keymatch = CURLKHMATCH_MISSING;
      break;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLKHMATCH_OK`

```
    case SSH_KNOWN_HOSTS_OK:
      keymatch = CURLKHMATCH_OK;
      break;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLKHSTAT_FINE`

```
 * 2. data->set.ssh_keyfunc callback is set. Then we do trust on first
 *    use. We even save on knownhosts if CURLKHSTAT_FINE_ADD_TO_FILE
 *    is r...
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLKHSTAT_FINE_ADD_TO_FILE`

```
 * 2. data->set.ssh_keyfunc callback is set. Then we do trust on first
 *    use. We even save on knownhosts if CURLKHSTAT_FINE_ADD_TO_FILE
 *    is r...
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLKHTYPE_DSS`

```
        case SSH_KEYTYPE_DSS:
          knownkey.keytype = CURLKHTYPE_DSS;
          break;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLKHTYPE_ECDSA`

```
        case SSH_KEYTYPE_ECDSA_P521:
          knownkey.keytype = CURLKHTYPE_ECDSA;
          break;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLKHTYPE_ED25519`

```
        case SSH_KEYTYPE_ED25519:
          knownkey.keytype = CURLKHTYPE_ED25519;
          break;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLKHTYPE_RSA`

```
        case SSH_KEYTYPE_RSA:
          knownkey.keytype = CURLKHTYPE_RSA;
          break;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLKHTYPE_RSA1`

```
        case SSH_KEYTYPE_RSA1:
          knownkey.keytype = CURLKHTYPE_RSA1;
          break;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLPROTO_SCP`

```
  PORT_SSH,                     /* defport */
  CURLPROTO_SCP,                /* protocol */
  CURLPROTO_SCP,                /* family */
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLPROTO_SFTP`

```
  PORT_SSH,                             /* defport */
  CURLPROTO_SFTP,                       /* protocol */
  CURLPROTO_SFTP,                       /...
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLSSH_AUTH_GSSAPI`

```
    case SSH_AUTH_GSSAPI:
      if(!(data->set.ssh_auth_types & CURLSSH_AUTH_GSSAPI)) {
        MOVE_TO_KEY_AUTH;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLSSH_AUTH_KEYBOARD`

```
    case SSH_AUTH_KEY_INIT:
      if(data->set.ssh_auth_types & CURLSSH_AUTH_KEYBOARD) {
        state(data, SSH_AUTH_KEY);
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLSSH_AUTH_PASSWORD`

```
    case SSH_AUTH_PASS_INIT:
      if(!(data->set.ssh_auth_types & CURLSSH_AUTH_PASSWORD)) {
        MOVE_TO_ERROR_STATE(CURLE_LOGIN_DENIED);
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLSSH_AUTH_PUBLICKEY`

```
    case SSH_AUTH_PKEY_INIT:
      if(!(data->set.ssh_auth_types & CURLSSH_AUTH_PUBLICKEY)) {
        MOVE_TO_GSSAPI_AUTH;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURL_CSELECT_IN`

```
       with both accordingly */
    data->state.select_bits = CURL_CSELECT_IN;

```

[↑ Back to docs](libssh_c_docs.md)

### `CURL_CSELECT_OUT`

```
         with both accordingly */
      data->state.select_bits = CURL_CSELECT_OUT;

```

[↑ Back to docs](libssh_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
  struct ssh_conn *sshc = &conn->proto.sshc;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](libssh_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
            if(size < 0) {
              failf(data, "Bad file size (%" CURL_FORMAT_CURL_OFF_T ")", size);
              MOVE_TO_ERROR_STATE(CURLE_BAD...
```

[↑ Back to docs](libssh_c_docs.md)

### `CURL_LIBSSH_VFS_SIZE_MASK`

```
        #ifdef _MSC_VER
        #define CURL_LIBSSH_VFS_SIZE_MASK "I64u"
        #else
```

[↑ Back to docs](libssh_c_docs.md)

### `CURL_MAX_READ_SIZE`

```

  DEBUGASSERT(len < CURL_MAX_READ_SIZE);

```

[↑ Back to docs](libssh_c_docs.md)

### `CURL_OFFT_FLOW`

```
          from_t = curlx_strtoofft(data->state.range, &ptr, 10, &from);
          if(from_t == CURL_OFFT_FLOW) {
            return CURLE_RANGE_ERROR;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURL_OFFT_INVAL`

```
          }
          if((to_t == CURL_OFFT_INVAL) /* no "to" value given */
             || (to >= size)) {
```

[↑ Back to docs](libssh_c_docs.md)

### `CURL_OFF_T_MAX`

```
          else {
            if((to - from) == CURL_OFF_T_MAX)
              return CURLE_RANGE_ERROR;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURL_READFUNC_ABORT`

```
              /* this checks for greater-than only to make sure that the
                 CURL_READFUNC_ABORT return code still aborts */
            ...
```

[↑ Back to docs](libssh_c_docs.md)

### `CURL_SEEKFUNC_CANTSEEK`

```

          if(seekerr != CURL_SEEKFUNC_CANTSEEK) {
            failf(data, "Could not seek stream");
```

[↑ Back to docs](libssh_c_docs.md)

### `CURL_SEEKFUNC_OK`

```
  int rc = SSH_NO_ERROR, err;
  int seekerr = CURL_SEEKFUNC_OK;
  const char *err_msg;
```

[↑ Back to docs](libssh_c_docs.md)

### `CURL_SOCKET_BAD`

```
      conn->sockfd = sock;
      conn->writesockfd = CURL_SOCKET_BAD;

```

[↑ Back to docs](libssh_c_docs.md)

### `CURL_XFER_RECV`

```
    }
    Curl_xfer_setup1(data, CURL_XFER_RECV, data->req.size, FALSE);

```

[↑ Back to docs](libssh_c_docs.md)

### `CURL_XFER_SEND`

```
      /* upload data */
      Curl_xfer_setup1(data, CURL_XFER_SEND, -1, FALSE);

```

[↑ Back to docs](libssh_c_docs.md)

### `CURLcode`

```
/* Local functions: */
static CURLcode myssh_connect(struct Curl_easy *data, bool *done);
static CURLcode myssh_multi_statemach(struct Curl_easy *data...
```

[↑ Back to docs](libssh_c_docs.md)

### `CURLofft`

```
          char *ptr2;
          CURLofft to_t;
          CURLofft from_t;
```

[↑ Back to docs](libssh_c_docs.md)

### `Case`

```

    /* Case an entry was found in a known hosts file */
    if(knownhostsentry) {
```

[↑ Back to docs](libssh_c_docs.md)

### `Check`

```

      /* Check if nextstate is set and move .nextstate could be POSTQUOTE_INIT
         After nextstate is executed, the control should come back to
```

[↑ Back to docs](libssh_c_docs.md)

### `Clear`

```
      else
        /* Clear file before writing (normal behavior) */
        flags = O_WRONLY|O_CREAT|O_TRUNC;
```

[↑ Back to docs](libssh_c_docs.md)

### `Completed`

```
          sshc->authed = TRUE;
          infof(data, "Completed public key authentication");
          state(data, SSH_AUTH_DONE);
```

[↑ Back to docs](libssh_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Red Hat, Inc.
 *
```

[↑ Back to docs](libssh_c_docs.md)

### `Could`

```
        if(rc != SSH_OK) {
          failf(data, "Could not load private key file %s",
                data->set.str[STRING_SSH_PRIVATE_KEY]);
```

[↑ Back to docs](libssh_c_docs.md)

### `Creating`

```

        infof(data, "Creating directory '%s'", protop->path);
        state(data, SSH_SFTP_CREATE_DIRS_MKDIR);
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_client_write`

```

        result = Curl_client_write(data, CLIENTWRITE_HEADER, tmp, strlen(tmp));
        free(tmp);
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_conn_forget_socket`

```
           bug is fixed in 0.10.0. */
        Curl_conn_forget_socket(data, FIRSTSOCKET);
      }
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_conn_is_connected`

```

  *connected = Curl_conn_is_connected(data->conn, FIRSTSOCKET);

```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_debug`

```
    }
    Curl_debug(data, CURLINFO_HEADER_OUT, (char *) "PWD\n", 4);
    Curl_debug(data, CURLINFO_HEADER_IN, tmp, strlen(tmp));
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_dyn_add`

```
        else {
          if(Curl_dyn_add(&sshc->readdir_buf, sshc->readdir_longentry)) {
            sshc->actualcode = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_dyn_addf`

```

      if(Curl_dyn_addf(&sshc->readdir_buf, " -> %s",
                       sshc->readdir_filename)) {
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_dyn_addn`

```
    case SSH_SFTP_READDIR_BOTTOM:
      if(Curl_dyn_addn(&sshc->readdir_buf, "\n", 1))
        result = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_dyn_free`

```
      Curl_safefree(sshc->quote_path2);
      Curl_dyn_free(&sshc->readdir_buf);
      Curl_safefree(sshc->readdir_linkPath);
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_dyn_init`

```
    return CURLE_OUT_OF_MEMORY;
  Curl_dyn_init(&sshc->readdir_buf, PATH_MAX * 2);

```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_dyn_len`

```
                                   Curl_dyn_ptr(&sshc->readdir_buf),
                                   Curl_dyn_len(&sshc->readdir_buf));

```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_dyn_ptr`

```
        result = Curl_client_write(data, CLIENTWRITE_BODY,
                                   Curl_dyn_ptr(&sshc->readdir_buf),
                      ...
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_dyn_reset`

```
    case SSH_SFTP_READDIR:
      Curl_dyn_reset(&sshc->readdir_buf);
      if(sshc->readdir_attrs)
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_easy`

```
/* Local functions: */
static CURLcode myssh_connect(struct Curl_easy *data, bool *done);
static CURLcode myssh_multi_statemach(struct Curl_easy *data...
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_expire`

```
         timeout here */
      Curl_expire(data, 0, EXPIRE_RUN_NOW);

```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_get_pathname`

```
   */
  result = Curl_get_pathname(&cp, &sshc->quote_path1, sshc->homedir);
  if(result) {
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_getdate_capped`

```
          strncasecompare(cmd, "mtime", 5)) {
    time_t date = Curl_getdate_capped(sshc->quote_path1);
    bool fail = FALSE;
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_getworkingpath`

```
    case SSH_SFTP_QUOTE_INIT:
      result = Curl_getworkingpath(data, sshc->homedir, &protop->path);
      if(result) {
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_scp = {
  "SCP",                        /* scheme */
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_handler_scp`

```

const struct Curl_handler Curl_handler_scp = {
  "SCP",                        /* scheme */
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_handler_sftp`

```

const struct Curl_handler Curl_handler_sftp = {
  "SFTP",                               /* scheme */
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_now`

```
    timediff_t left = 1000;
    struct curltime now = Curl_now();

```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_pgrsDone`

```
    Curl_safefree(protop->path);
  if(Curl_pgrsDone(data))
    return CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_pgrsSetDownloadCounter`

```
  Curl_pgrsSetUploadCounter(data, 0);
  Curl_pgrsSetDownloadCounter(data, 0);
  Curl_pgrsSetUploadSize(data, -1);
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_pgrsSetDownloadSize`

```
    case SSH_SFTP_READDIR_INIT:
      Curl_pgrsSetDownloadSize(data, -1);
      if(data->req.no_body) {
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```

  Curl_pgrsSetUploadCounter(data, 0);
  Curl_pgrsSetDownloadCounter(data, 0);
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_pgrsSetUploadSize`

```
          data->req.size = data->state.infilesize;
          Curl_pgrsSetUploadSize(data, data->state.infilesize);
        }
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_pgrsTime`

```

      Curl_pgrsTime(data, TIMER_APPCONNECT);      /* SSH is connected */

```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_pgrsUpdate`

```
    if(!disconnect) {
      if(Curl_pgrsUpdate(data))
        return CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_protocol_connect`

```
/*
 * Curl_ssh_connect() gets called from Curl_protocol_connect() to allow us to
 * do protocol-specific actions at connect-time.
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_recv`

```

static Curl_recv scp_recv, sftp_recv;
static Curl_send scp_send, sftp_send;
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_safefree`

```
    case SSH_SFTP_NEXT_QUOTE:
      Curl_safefree(sshc->quote_path1);
      Curl_safefree(sshc->quote_path2);
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_send`

```
static Curl_recv scp_recv, sftp_recv;
static Curl_send scp_send, sftp_send;

```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_set_in_callback`

```

      Curl_set_in_callback(data, true);
      rc = func(data, knownkeyp, /* from the knownhosts file */
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_sockaddr_storage`

```
#include "parsedate.h"          /* for the week day and month names */
#include "sockaddr.h"           /* required for Curl_sockaddr_storage */
#inclu...
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_socket_check`

```
      /* wait for the socket to become ready */
      (void) Curl_socket_check(fd_read, CURL_SOCKET_BAD,
                               CURL_SOCKET_BA...
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_speedcheck`

```

      result = Curl_speedcheck(data, now);
      if(result)
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_ssh_cleanup`

```

void Curl_ssh_cleanup(void)
{
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_ssh_connect`

```
/*
 * Curl_ssh_connect() gets called from Curl_protocol_connect() to allow us to
 * do protocol-specific actions at connect-time.
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_ssh_init`

```

CURLcode Curl_ssh_init(void)
{
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_ssh_version`

```

void Curl_ssh_version(char *buffer, size_t buflen)
{
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_timeleft`

```

      left = Curl_timeleft(data, NULL, FALSE);
      if(left < 0) {
```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_xfer_setup`

```
      /* upload data */
      Curl_xfer_setup1(data, CURL_XFER_SEND, -1, FALSE);

```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_xfer_setup1`

```
      /* upload data */
      Curl_xfer_setup1(data, CURL_XFER_SEND, -1, FALSE);

```

[↑ Back to docs](libssh_c_docs.md)

### `Curl_xfer_setup_nop`

```
      /* no data to transfer */
      Curl_xfer_setup_nop(data);
      state(data, SSH_STOP);
```

[↑ Back to docs](libssh_c_docs.md)

### `Currently`

```
        if(rc == SSH_AGAIN) {
          /* Currently the ssh_scp_close handles waiting for EOF in
           * blocking way.
```

[↑ Back to docs](libssh_c_docs.md)

### `call`

```
 *    hash (90s style auth, not sure we should have it here)
 * 2. data->set.ssh_keyfunc callback is set. Then we do trust on first
 *    use. We even...
```

[↑ Back to docs](libssh_c_docs.md)

### `callback`

```
 *    hash (90s style auth, not sure we should have it here)
 * 2. data->set.ssh_keyfunc callback is set. Then we do trust on first
 *    use. We even...
```

[↑ Back to docs](libssh_c_docs.md)

### `called`

```
 * to will be set to TRUE if the libssh function returns SSH_AGAIN
 * meaning it wants to be called again when the socket is ready
 */
```

[↑ Back to docs](libssh_c_docs.md)

### `calloc`

```

  data->req.p.ssh = ssh = calloc(1, sizeof(struct SSHPROTO));
  if(!ssh)
```

[↑ Back to docs](libssh_c_docs.md)

### `can`

```
/*
 * ssh_statemach_act() runs the SSH state machine as far as it can without
 * blocking and without reaching the end. The data the pointer 'block' p...
```

[↑ Back to docs](libssh_c_docs.md)

### `cancels`

```
     can, the command will be allowed to fail without it causing any
     aborts or cancels etc. It will cause libcurl to act as if the command
     i...
```

[↑ Back to docs](libssh_c_docs.md)

### `cannot`

```
          }
          /* seekerr == CURL_SEEKFUNC_CANTSEEK (cannot seek to offset) */
          do {
```

[↑ Back to docs](libssh_c_docs.md)

### `capped`

```
          strncasecompare(cmd, "mtime", 5)) {
    time_t date = Curl_getdate_capped(sshc->quote_path1);
    bool fail = FALSE;
```

[↑ Back to docs](libssh_c_docs.md)

### `case`

```
#include "strdup.h"
#include "strcase.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](libssh_c_docs.md)

### `cause`

```
     can, the command will be allowed to fail without it causing any
     aborts or cancels etc. It will cause libcurl to act as if the command
     i...
```

[↑ Back to docs](libssh_c_docs.md)

### `causing`

```
  /* if a command starts with an asterisk, which a legal SFTP command never
     can, the command will be allowed to fail without it causing any
     ...
```

[↑ Back to docs](libssh_c_docs.md)

### `cfilters`

```
#include "vtls/vtls.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](libssh_c_docs.md)

### `change`

```
 */
/* This is the ONLY way to change SSH state! */
static void mystate(struct Curl_easy *data, sshstate nowstate
```

[↑ Back to docs](libssh_c_docs.md)

### `channel`

```
        if(rc != SSH_OK) {
          infof(data, "Failed to close libssh scp channel: %s",
                ssh_get_error(sshc->ssh_session));
```

[↑ Back to docs](libssh_c_docs.md)

### `char`

```
    if(x) {                                     \
      ssh_string_free_char(x);                  \
      x = NULL;                                 \
```

[↑ Back to docs](libssh_c_docs.md)

### `check`

```
#include "url.h"
#include "speedcheck.h"
#include "getinfo.h"
```

[↑ Back to docs](libssh_c_docs.md)

### `checks`

```
            if((actuallyread == 0) || (actuallyread > readthisamountnow)) {
              /* this checks for greater-than only to make sure that the
 ...
```

[↑ Back to docs](libssh_c_docs.md)

### `chgrp`

```
   */
  if(strncasecompare(cmd, "chgrp ", 6) ||
     strncasecompare(cmd, "chmod ", 6) ||
```

[↑ Back to docs](libssh_c_docs.md)

### `chmod`

```
  if(strncasecompare(cmd, "chgrp ", 6) ||
     strncasecompare(cmd, "chmod ", 6) ||
     strncasecompare(cmd, "chown ", 6) ||
```

[↑ Back to docs](libssh_c_docs.md)

### `choices`

```

      /* Two choices, (1) private key was given on CMD,
       * (2) use the "default" keys. */
```

[↑ Back to docs](libssh_c_docs.md)

### `chown`

```
     strncasecompare(cmd, "chmod ", 6) ||
     strncasecompare(cmd, "chown ", 6) ||
     strncasecompare(cmd, "atime ", 6) ||
```

[↑ Back to docs](libssh_c_docs.md)

### `cleanup`

```
            "Denied establishing ssh session: md5 fingerprint not available");
      goto cleanup;
    }
```

[↑ Back to docs](libssh_c_docs.md)

### `clear`

```
        }
        rc = 0; /* clear rc and continue */
      }
```

[↑ Back to docs](libssh_c_docs.md)

### `close`

```
      if(sshc->sftp_file)
        sftp_close(sshc->sftp_file);
      sshc->sftp_file =
```

[↑ Back to docs](libssh_c_docs.md)

### `closed`

```
    case SSH_SFTP_READDIR_DONE:
      sftp_closedir(sshc->sftp_dir);
      sshc->sftp_dir = NULL;
```

[↑ Back to docs](libssh_c_docs.md)

### `cmd`

```
   */
  char *cmd = sshc->quote_item->data;
  sshc->acceptfail = FALSE;
```

[↑ Back to docs](libssh_c_docs.md)

### `code`

```
/* Local functions: */
static CURLcode myssh_connect(struct Curl_easy *data, bool *done);
static CURLcode myssh_multi_statemach(struct Curl_easy *data...
```

[↑ Back to docs](libssh_c_docs.md)

### `com`

```

    if(!strcasecompare(md5buffer, pubkey_md5)) {
      failf(data,
```

[↑ Back to docs](libssh_c_docs.md)

### `come`

```
      /* Check if nextstate is set and move .nextstate could be POSTQUOTE_INIT
         After nextstate is executed, the control should come back to
 ...
```

[↑ Back to docs](libssh_c_docs.md)

### `command`

```
      if(data->set.quote) {
        infof(data, "Sending quote commands");
        sshc->quote_item = data->set.quote;
```

[↑ Back to docs](libssh_c_docs.md)

### `commands`

```
      if(data->set.quote) {
        infof(data, "Sending quote commands");
        sshc->quote_item = data->set.quote;
```

[↑ Back to docs](libssh_c_docs.md)

### `complete`

```
        sshc->authed = TRUE;
        infof(data, "completed keyboard interactive authentication");
        state(data, SSH_AUTH_DONE);
```

[↑ Back to docs](libssh_c_docs.md)

### `completed`

```
        sshc->authed = TRUE;
        infof(data, "completed keyboard interactive authentication");
        state(data, SSH_AUTH_DONE);
```

[↑ Back to docs](libssh_c_docs.md)

### `completely`

```
      Curl_xfer_setup_nop(data);
      infof(data, "File already completely downloaded");
      state(data, SSH_STOP);
```

[↑ Back to docs](libssh_c_docs.md)

### `compression`

```

  if(data->set.ssh_compression) {
    rc = ssh_options_set(ssh->ssh_session, SSH_OPTIONS_COMPRESSION,
```

[↑ Back to docs](libssh_c_docs.md)

### `configuration`

```
  if(rc != SSH_OK) {
    infof(data, "Could not parse SSH configuration files");
    /* ignore */
```

[↑ Back to docs](libssh_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "inet_ntop.h"
```

[↑ Back to docs](libssh_c_docs.md)

### `connclose`

```

      connclose(conn, "SSH session free");
      sshc->state = SSH_SESSION_FREE;   /* current */
```

[↑ Back to docs](libssh_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "inet_ntop.h"
```

[↑ Back to docs](libssh_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                    /* do_more */
  myssh_connect,                /* connect_it */
  myssh_multi_statemach,        /* connecting */
```

[↑ Back to docs](libssh_c_docs.md)

### `connectdata`

```
static CURLcode scp_disconnect(struct Curl_easy *data,
                               struct connectdata *conn,
                               bool de...
```

[↑ Back to docs](libssh_c_docs.md)

### `connected`

```
CURLcode sftp_perform(struct Curl_easy *data,
                      bool *connected,
                      bool *dophase_done);
```

[↑ Back to docs](libssh_c_docs.md)

### `connecting`

```
  myssh_connect,                /* connect_it */
  myssh_multi_statemach,        /* connecting */
  scp_doing,                    /* doing */
```

[↑ Back to docs](libssh_c_docs.md)


## D

### `DEBUGASSERT`

```

      DEBUGASSERT(sshc->ssh_session == NULL);
      DEBUGASSERT(sshc->scp_session == NULL);
```

[↑ Back to docs](libssh_c_docs.md)

### `DEBUGBUILD`

```

#ifndef DEBUGBUILD
#define state(x,y) mystate(x,y)
```

[↑ Back to docs](libssh_c_docs.md)

### `DEBUGF`

```
         working path will not. */
      DEBUGF(infof(data, "SSH CONNECT phase done"));
      state(data, SSH_STOP);
```

[↑ Back to docs](libssh_c_docs.md)

### `DEFER`

```
        break;
      default: /* REJECT/DEFER */
        rc = SSH_ERROR;
```

[↑ Back to docs](libssh_c_docs.md)

### `DISCONNECT`

```
    "SSH_SCP_CHANNEL_FREE",
    "SSH_SESSION_DISCONNECT",
    "SSH_SESSION_FREE",
```

[↑ Back to docs](libssh_c_docs.md)

### `DONE`

```
    "SSH_AUTH_GSSAPI",
    "SSH_AUTH_DONE",
    "SSH_SFTP_INIT",
```

[↑ Back to docs](libssh_c_docs.md)

### `DO_DONE`

```
/* called by the multi interface to figure out what socket(s) to wait for and
   for what actions in the DO_DONE, PERFORM and WAITPERFORM states */
st...
```

[↑ Back to docs](libssh_c_docs.md)

### `DOing`

```

/* called from multi.c while DOing */
static CURLcode scp_doing(struct Curl_easy *data, bool *dophase_done)
```

[↑ Back to docs](libssh_c_docs.md)

### `Denied`

```
      failf(data,
            "Denied establishing ssh session: md5 fingerprint not available");
      goto cleanup;
```

[↑ Back to docs](libssh_c_docs.md)


## E

### `EOF`

```
    "SSH_SCP_DONE",
    "SSH_SCP_SEND_EOF",
    "SSH_SCP_WAIT_EOF",
```

[↑ Back to docs](libssh_c_docs.md)

### `EXPIRE_RUN_NOW`

```
         timeout here */
      Curl_expire(data, 0, EXPIRE_RUN_NOW);

```

[↑ Back to docs](libssh_c_docs.md)

### `Error`

```
  if(ssh_init()) {
    DEBUGF(fprintf(stderr, "Error: libssh_init failed\n"));
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](libssh_c_docs.md)


## F

### `FAILURE`

```
              ssh_get_error(sshc->ssh_session));
        MOVE_TO_ERROR_STATE(sftp_error_to_CURLE(SSH_FX_FAILURE));
        break;
```

[↑ Back to docs](libssh_c_docs.md)

### `FALLTHROUGH`

```

      FALLTHROUGH();
    case 1:
```

[↑ Back to docs](libssh_c_docs.md)

### `FALSE`

```
    case SSH_AUTHLIST:{
        sshc->authed = FALSE;

```

[↑ Back to docs](libssh_c_docs.md)

### `FIRSTSOCKET`

```
  struct ssh_conn *sshc = &conn->proto.sshc;
  curl_socket_t sock = conn->sock[FIRSTSOCKET];
  int rc = SSH_NO_ERROR, err;
```

[↑ Back to docs](libssh_c_docs.md)

### `FTP`

```
/*
 * SFTP protocol handler.
 */
```

[↑ Back to docs](libssh_c_docs.md)

### `Failed`

```
      else {
        infof(data, "Failed public key authentication (rc: %d)", rc);
        MOVE_TO_GSSAPI_AUTH;
```

[↑ Back to docs](libssh_c_docs.md)

### `Failure`

```
      if(rc != SSH_OK) {
        failf(data, "Failure establishing ssh session");
        MOVE_TO_ERROR_STATE(CURLE_FAILED_INIT);
```

[↑ Back to docs](libssh_c_docs.md)

### `File`

```
      Curl_xfer_setup_nop(data);
      infof(data, "File already completely downloaded");
      state(data, SSH_STOP);
```

[↑ Back to docs](libssh_c_docs.md)

### `Functions`

```

      /* Functions from the SCP subsystem cannot handle/return SSH_AGAIN */
      ssh_set_blocking(sshc->ssh_session, 1);
```

[↑ Back to docs](libssh_c_docs.md)


## G

### `GETSOCK_BLANK`

```
{
  int bitmap = GETSOCK_BLANK;
  (void)data;
```

[↑ Back to docs](libssh_c_docs.md)

### `GETSOCK_READSOCK`

```
  if(conn->waitfor & KEEP_RECV)
    bitmap |= GETSOCK_READSOCK(FIRSTSOCKET);

```

[↑ Back to docs](libssh_c_docs.md)

### `GETSOCK_WRITESOCK`

```
  if(conn->waitfor & KEEP_SEND)
    bitmap |= GETSOCK_WRITESOCK(FIRSTSOCKET);

```

[↑ Back to docs](libssh_c_docs.md)

### `GSSAPI`

```
    "SSH_AUTH_KEY",
    "SSH_AUTH_GSSAPI",
    "SSH_AUTH_DONE",
```

[↑ Back to docs](libssh_c_docs.md)

### `Get`

```
#if LIBSSH_VERSION_INT >= SSH_VERSION_INT(0,9,0)
    /* Get the known_key from the known hosts file */
    vstate = ssh_session_get_known_hosts_entry(...
```

[↑ Back to docs](libssh_c_docs.md)


## H

### `HAS_STATVFS_SUPPORT`

```
  }
#ifdef HAS_STATVFS_SUPPORT
  else if(strncasecompare(cmd, "statvfs ", 8)) {
```

[↑ Back to docs](libssh_c_docs.md)

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](libssh_c_docs.md)

### `HAVE_FCNTL_H`

```
#endif
#ifdef HAVE_FCNTL_H
#include <fcntl.h>
```

[↑ Back to docs](libssh_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](libssh_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](libssh_c_docs.md)

### `HAVE_SYS_STAT_H`

```

#ifdef HAVE_SYS_STAT_H
#include <sys/stat.h>
```

[↑ Back to docs](libssh_c_docs.md)

### `HAVE_UNISTD_H`

```
#endif
#ifdef HAVE_UNISTD_H
#include <unistd.h>
```

[↑ Back to docs](libssh_c_docs.md)

### `HTTP`

```
#include "escape.h"
#include "http.h"               /* for HTTP proxy tunnel stuff */
#include "ssh.h"
```

[↑ Back to docs](libssh_c_docs.md)

### `Hat`

```
 *
 * Copyright (C) Red Hat, Inc.
 *
```

[↑ Back to docs](libssh_c_docs.md)


## I

### `I64u`

```
        #ifdef _MSC_VER
        #define CURL_LIBSSH_VFS_SIZE_MASK "I64u"
        #else
```

[↑ Back to docs](libssh_c_docs.md)

### `ISBLANK`

```
          }
          while(*ptr && (ISBLANK(*ptr) || (*ptr == '-')))
            ptr++;
```

[↑ Back to docs](libssh_c_docs.md)

### `ISDIGIT`

```
    sshc->quote_attrs->gid = (uint32_t)strtoul(sshc->quote_path1, NULL, 10);
    if(sshc->quote_attrs->gid == 0 && !ISDIGIT(sshc->quote_path1[0]) &&
 ...
```

[↑ Back to docs](libssh_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](libssh_c_docs.md)

### `Inc`

```
 *
 * Copyright (C) Red Hat, Inc.
 *
```

[↑ Back to docs](libssh_c_docs.md)

### `Instead`

```
   * SFTP is a binary protocol, so we do not send text commands
   * to the server. Instead, we scan for commands used by
   * OpenSSH's sftp program ...
```

[↑ Back to docs](libssh_c_docs.md)


## K

### `KEEP_RECV`

```

  if(conn->waitfor & KEEP_RECV)
    bitmap |= GETSOCK_READSOCK(FIRSTSOCKET);
```

[↑ Back to docs](libssh_c_docs.md)

### `KEEP_SEND`

```

  if(conn->waitfor & KEEP_SEND)
    bitmap |= GETSOCK_WRITESOCK(FIRSTSOCKET);
```

[↑ Back to docs](libssh_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](libssh_c_docs.md)

### `Known`

```
  if(data->set.str[STRING_SSH_KNOWNHOSTS]) {
    infof(data, "Known hosts: %s", data->set.str[STRING_SSH_KNOWNHOSTS]);
    rc = ssh_options_set(ssh->s...
```

[↑ Back to docs](libssh_c_docs.md)

### `Kolcun`

```
 * Authors: Nikos Mavrogiannopoulos, Tomas Mraz, Stanislav Zidek,
 *          Robert Kolcun, Andreas Schneider
 *
```

[↑ Back to docs](libssh_c_docs.md)


## L

### `LIBSSH_VERSION_INT`

```

#if LIBSSH_VERSION_INT >= SSH_VERSION_INT(0,9,0)
  struct ssh_knownhosts_entry *knownhostsentry = NULL;
```

[↑ Back to docs](libssh_c_docs.md)

### `Let`

```
      if(data->state.resume_from > 0) {
        /* Let's read off the proper amount of bytes from the input. */
        if(data->set.seek_func) {
```

[↑ Back to docs](libssh_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](libssh_c_docs.md)

### `Local`

```

/* Local functions: */
static CURLcode myssh_connect(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](libssh_c_docs.md)


## M

### `MD5`

```
/* Multiple options:
 * 1. data->set.str[STRING_SSH_HOST_PUBLIC_KEY_MD5] is set with an MD5
 *    hash (90s style auth, not sure we should have it her...
```

[↑ Back to docs](libssh_c_docs.md)

### `MOVE_TO_ERROR_STATE`

```

#define MOVE_TO_ERROR_STATE(_r) do {            \
    state(data, SSH_SESSION_DISCONNECT);        \
```

[↑ Back to docs](libssh_c_docs.md)

### `MOVE_TO_GSSAPI_AUTH`

```

#define MOVE_TO_GSSAPI_AUTH do {                                \
    if(sshc->auth_methods & SSH_AUTH_METHOD_GSSAPI_MIC) {       \
```

[↑ Back to docs](libssh_c_docs.md)

### `MOVE_TO_KEY_AUTH`

```

#define MOVE_TO_KEY_AUTH do {                                   \
    if(sshc->auth_methods & SSH_AUTH_METHOD_INTERACTIVE) {      \
```

[↑ Back to docs](libssh_c_docs.md)

### `MOVE_TO_PASSWD_AUTH`

```

#define MOVE_TO_PASSWD_AUTH do {                        \
    if(sshc->auth_methods & SSH_AUTH_METHOD_PASSWORD) { \
```

[↑ Back to docs](libssh_c_docs.md)

### `MOVE_TO_SFTP_CLOSE_STATE`

```

#define MOVE_TO_SFTP_CLOSE_STATE() do {                         \
    state(data, SSH_SFTP_CLOSE);                                \
```

[↑ Back to docs](libssh_c_docs.md)

### `MUST`

```
      /* during weird times when we have been prematurely aborted, the channel
         is still alive when we reach this state and we MUST kill the c...
```

[↑ Back to docs](libssh_c_docs.md)

### `Mavrogiannopoulos`

```
 *
 * Authors: Nikos Mavrogiannopoulos, Tomas Mraz, Stanislav Zidek,
 *          Robert Kolcun, Andreas Schneider
```

[↑ Back to docs](libssh_c_docs.md)

### `Mraz`

```
 *
 * Authors: Nikos Mavrogiannopoulos, Tomas Mraz, Stanislav Zidek,
 *          Robert Kolcun, Andreas Schneider
```

[↑ Back to docs](libssh_c_docs.md)

### `Multiple`

```

/* Multiple options:
 * 1. data->set.str[STRING_SSH_HOST_PUBLIC_KEY_MD5] is set with an MD5
```

[↑ Back to docs](libssh_c_docs.md)


## N

### `NULL`

```
      ssh_string_free_char(x);                  \
      x = NULL;                                 \
    }                                           \
```

[↑ Back to docs](libssh_c_docs.md)

### `Nikos`

```
 *
 * Authors: Nikos Mavrogiannopoulos, Tomas Mraz, Stanislav Zidek,
 *          Robert Kolcun, Andreas Schneider
```

[↑ Back to docs](libssh_c_docs.md)

### `Now`

```
        }
        /* Now store the number of bytes we are expected to download */
        data->req.size = size - data->state.resume_from;
```

[↑ Back to docs](libssh_c_docs.md)


## O

### `ONLY`

```
 */
/* This is the ONLY way to change SSH state! */
static void mystate(struct Curl_easy *data, sshstate nowstate
```

[↑ Back to docs](libssh_c_docs.md)

### `O_APPEND`

```
        /* Try to open for append, but create if nonexisting */
        flags = O_WRONLY|O_CREAT|O_APPEND;
      else if(data->state.resume_from > 0)
```

[↑ Back to docs](libssh_c_docs.md)

### `O_CREAT`

```
        /* Try to open for append, but create if nonexisting */
        flags = O_WRONLY|O_CREAT|O_APPEND;
      else if(data->state.resume_from > 0)
```

[↑ Back to docs](libssh_c_docs.md)

### `O_RDONLY`

```
      sshc->sftp_file = sftp_open(sshc->sftp_session, protop->path,
                                  O_RDONLY, (mode_t)data->set.new_file_perms);
   ...
```

[↑ Back to docs](libssh_c_docs.md)

### `O_TRUNC`

```
        /* Clear file before writing (normal behavior) */
        flags = O_WRONLY|O_CREAT|O_TRUNC;

```

[↑ Back to docs](libssh_c_docs.md)

### `O_WRONLY`

```
        /* Try to open for append, but create if nonexisting */
        flags = O_WRONLY|O_CREAT|O_APPEND;
      else if(data->state.resume_from > 0)
```

[↑ Back to docs](libssh_c_docs.md)

### `Offset`

```
          if(from > size) {
            failf(data, "Offset (%"
                  CURL_FORMAT_CURL_OFF_T ") was beyond file size (%"
```

[↑ Back to docs](libssh_c_docs.md)

### `OpenSSH`

```
   * to the server. Instead, we scan for commands used by
   * OpenSSH's sftp program and call the appropriate libssh
   * functions.
```

[↑ Back to docs](libssh_c_docs.md)

### `Operation`

```
      if(left < 0) {
        failf(data, "Operation timed out");
        return CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](libssh_c_docs.md)

### `Out`

```
    if(result == CURLE_OUT_OF_MEMORY)
      failf(data, "Out of memory");
    else
```

[↑ Back to docs](libssh_c_docs.md)


## P

### `PATH_MAX`

```
    return CURLE_OUT_OF_MEMORY;
  Curl_dyn_init(&sshc->readdir_buf, PATH_MAX * 2);

```

[↑ Back to docs](libssh_c_docs.md)

### `PERFORM`

```
/* called by the multi interface to figure out what socket(s) to wait for and
   for what actions in the DO_DONE, PERFORM and WAITPERFORM states */
st...
```

[↑ Back to docs](libssh_c_docs.md)

### `PORT_SSH`

```
  ZERO_NULL,                    /* attach connection */
  PORT_SSH,                     /* defport */
  CURLPROTO_SCP,                /* protocol */
```

[↑ Back to docs](libssh_c_docs.md)

### `POSTQUOTE`

```
    "SSH_SFTP_QUOTE_INIT",
    "SSH_SFTP_POSTQUOTE_INIT",
    "SSH_SFTP_QUOTE",
```

[↑ Back to docs](libssh_c_docs.md)

### `POSTQUOTE_INIT`

```
    "SSH_SFTP_QUOTE_INIT",
    "SSH_SFTP_POSTQUOTE_INIT",
    "SSH_SFTP_QUOTE",
```

[↑ Back to docs](libssh_c_docs.md)

### `PRIu64`

```
        #else
        #define CURL_LIBSSH_VFS_SIZE_MASK PRIu64
        #endif
```

[↑ Back to docs](libssh_c_docs.md)

### `PROTOPT_CLOSEACTION`

```
  CURLPROTO_SCP,                /* family */
  PROTOPT_DIRLOCK | PROTOPT_CLOSEACTION | PROTOPT_NOURLQUERY    /* flags */
};
```

[↑ Back to docs](libssh_c_docs.md)

### `PROTOPT_DIRLOCK`

```
  CURLPROTO_SCP,                /* family */
  PROTOPT_DIRLOCK | PROTOPT_CLOSEACTION | PROTOPT_NOURLQUERY    /* flags */
};
```

[↑ Back to docs](libssh_c_docs.md)

### `PROTOPT_NOURLQUERY`

```
  CURLPROTO_SCP,                /* family */
  PROTOPT_DIRLOCK | PROTOPT_CLOSEACTION | PROTOPT_NOURLQUERY    /* flags */
};
```

[↑ Back to docs](libssh_c_docs.md)

### `PWD`

```
    }
    Curl_debug(data, CURLINFO_HEADER_OUT, (char *) "PWD\n", 4);
    Curl_debug(data, CURLINFO_HEADER_IN, tmp, strlen(tmp));
```

[↑ Back to docs](libssh_c_docs.md)

### `Post`

```
  if(!status) {
    /* Post quote commands are executed after the SFTP_CLOSE state to avoid
       errors that could happen due to open file handles d...
```

[↑ Back to docs](libssh_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](libssh_c_docs.md)


## Q

### `QUIT`

```
    "SSH_SESSION_FREE",
    "QUIT"
  };
```

[↑ Back to docs](libssh_c_docs.md)

### `QUOTE_SETSTAT`

```
    "SSH_SFTP_QUOTE_STAT",
    "SSH_SFTP_QUOTE_SETSTAT",
    "SSH_SFTP_QUOTE_SYMLINK",
```

[↑ Back to docs](libssh_c_docs.md)


## R

### `REJECT`

```
        break;
      default: /* REJECT/DEFER */
        rc = SSH_ERROR;
```

[↑ Back to docs](libssh_c_docs.md)

### `Red`

```
 *
 * Copyright (C) Red Hat, Inc.
 *
```

[↑ Back to docs](libssh_c_docs.md)

### `Remote`

```
            "Denied establishing ssh session: mismatch md5 fingerprint. "
            "Remote %s is not equal to %s", md5buffer, pubkey_md5);
      rc...
```

[↑ Back to docs](libssh_c_docs.md)

### `Return`

```
 *
 * Returns SSH_OK or SSH_ERROR.
 */
```

[↑ Back to docs](libssh_c_docs.md)

### `Returns`

```
 *
 * Returns SSH_OK or SSH_ERROR.
 */
```

[↑ Back to docs](libssh_c_docs.md)

### `Robert`

```
 * Authors: Nikos Mavrogiannopoulos, Tomas Mraz, Stanislav Zidek,
 *          Robert Kolcun, Andreas Schneider
 *
```

[↑ Back to docs](libssh_c_docs.md)


## S

### `SCP`

```
/*
 * SCP protocol handler.
 */
```

[↑ Back to docs](libssh_c_docs.md)

### `SEEK_SET`

```
          seekerr = data->set.seek_func(data->set.seek_client,
                                        data->state.resume_from, SEEK_SET);
          C...
```

[↑ Back to docs](libssh_c_docs.md)

### `SFTP`

```
/*
 * SFTP protocol handler.
 */
```

[↑ Back to docs](libssh_c_docs.md)

### `SFTP_CLOSE`

```
    "SSH_SFTP_DOWNLOAD_STAT",
    "SSH_SFTP_CLOSE",
    "SSH_SFTP_SHUTDOWN",
```

[↑ Back to docs](libssh_c_docs.md)

### `SIZEOF_TIME_T`

```
    }
#if SIZEOF_TIME_T > 4
    else if(date > 0xffffffff) {
```

[↑ Back to docs](libssh_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH`

```

#ifdef USE_LIBSSH

```

[↑ Back to docs](libssh_c_docs.md)

### `SSHPROTO`

```
  struct connectdata *conn = data->conn;
  struct SSHPROTO *protop = data->req.p.ssh;
  struct ssh_conn *sshc = &conn->proto.sshc;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AGAIN`

```
      if(rc == SSH_AUTH_AGAIN)
        return SSH_AGAIN;

```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTHLIST`

```
    "SSH_HOSTKEY",
    "SSH_AUTHLIST",
    "SSH_AUTH_PKEY_INIT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_AGAIN`

```
      rc = ssh_userauth_kbdint(sshc->ssh_session, NULL, NULL);
      if(rc == SSH_AUTH_AGAIN)
        return SSH_AGAIN;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_AGENT`

```
    "SSH_AUTH_PASS",
    "SSH_AUTH_AGENT_INIT",
    "SSH_AUTH_AGENT_LIST",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_AGENT_INIT`

```
    "SSH_AUTH_PASS",
    "SSH_AUTH_AGENT_INIT",
    "SSH_AUTH_AGENT_LIST",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_AGENT_LIST`

```
    "SSH_AUTH_AGENT_INIT",
    "SSH_AUTH_AGENT_LIST",
    "SSH_AUTH_AGENT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_DONE`

```
    "SSH_AUTH_GSSAPI",
    "SSH_AUTH_DONE",
    "SSH_SFTP_INIT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_ERROR`

```
        }
        else if(rc == SSH_AUTH_ERROR) {
          MOVE_TO_ERROR_STATE(CURLE_LOGIN_DENIED);
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_GSSAPI`

```
    "SSH_AUTH_KEY",
    "SSH_AUTH_GSSAPI",
    "SSH_AUTH_DONE",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_HOST`

```
    "SSH_AUTH_AGENT",
    "SSH_AUTH_HOST_INIT",
    "SSH_AUTH_HOST",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_HOST_INIT`

```
    "SSH_AUTH_AGENT",
    "SSH_AUTH_HOST_INIT",
    "SSH_AUTH_HOST",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_INFO`

```

      if(rc != SSH_AUTH_INFO)
        return SSH_ERROR;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_KEY`

```
    "SSH_AUTH_HOST",
    "SSH_AUTH_KEY_INIT",
    "SSH_AUTH_KEY",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_KEY_INIT`

```
    "SSH_AUTH_HOST",
    "SSH_AUTH_KEY_INIT",
    "SSH_AUTH_KEY",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_METHOD_GSSAPI_MIC`

```
#define MOVE_TO_GSSAPI_AUTH do {                                \
    if(sshc->auth_methods & SSH_AUTH_METHOD_GSSAPI_MIC) {       \
      rc = SSH_OK;...
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_METHOD_INTERACTIVE`

```
#define MOVE_TO_KEY_AUTH do {                                   \
    if(sshc->auth_methods & SSH_AUTH_METHOD_INTERACTIVE) {      \
      rc = SSH_OK;...
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_METHOD_PASSWORD`

```
#define MOVE_TO_PASSWD_AUTH do {                        \
    if(sshc->auth_methods & SSH_AUTH_METHOD_PASSWORD) { \
      rc = SSH_OK;                ...
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_METHOD_PUBLICKEY`

```
          infof(data, "SSH authentication methods available: %s%s%s%s",
                sshc->auth_methods & SSH_AUTH_METHOD_PUBLICKEY ?
             ...
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_PASS`

```
    "SSH_AUTH_PKEY",
    "SSH_AUTH_PASS_INIT",
    "SSH_AUTH_PASS",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_PASS_INIT`

```
    "SSH_AUTH_PKEY",
    "SSH_AUTH_PASS_INIT",
    "SSH_AUTH_PASS",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_PKEY`

```
    "SSH_AUTHLIST",
    "SSH_AUTH_PKEY_INIT",
    "SSH_AUTH_PKEY",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_PKEY_INIT`

```
    "SSH_AUTHLIST",
    "SSH_AUTH_PKEY_INIT",
    "SSH_AUTH_PKEY",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_AUTH_SUCCESS`

```
        return SSH_AGAIN;
      else if(rc == SSH_AUTH_SUCCESS)
        rc = SSH_OK;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_ERROR`

```
 *
 * Returns SSH_OK or SSH_ERROR.
 */
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_FILEXFER_ATTR_ACMODTIME`

```

    sshc->quote_attrs->flags |= SSH_FILEXFER_ATTR_ACMODTIME;
  }
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_FILEXFER_ATTR_PERMISSIONS`

```

          if((sshc->readdir_attrs->flags & SSH_FILEXFER_ATTR_PERMISSIONS) &&
             ((sshc->readdir_attrs->permissions & SSH_S_IFMT) ==
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_FILEXFER_ATTR_SIZE`

```
      if(!attrs ||
              !(attrs->flags & SSH_FILEXFER_ATTR_SIZE) ||
              (attrs->size == 0)) {
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_FILEXFER_ATTR_UIDGID`

```
    }
    sshc->quote_attrs->flags |= SSH_FILEXFER_ATTR_UIDGID;
  }
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_FX_FAILURE`

```
              ssh_get_error(sshc->ssh_session));
        MOVE_TO_ERROR_STATE(sftp_error_to_CURLE(SSH_FX_FAILURE));
        break;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_FX_FILE_ALREADY_EXISTS`

```

    case SSH_FX_FILE_ALREADY_EXISTS:
      return CURLE_REMOTE_FILE_EXISTS;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_FX_NO_SUCH_FILE`

```

    case SSH_FX_NO_SUCH_FILE:
    case SSH_FX_NO_SUCH_PATH:
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_FX_NO_SUCH_PATH`

```
    case SSH_FX_NO_SUCH_FILE:
    case SSH_FX_NO_SUCH_PATH:
      return CURLE_REMOTE_FILE_NOT_FOUND;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_FX_OK`

```
  switch(err) {
    case SSH_FX_OK:
      return CURLE_OK;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_FX_PERMISSION_DENIED`

```

    case SSH_FX_PERMISSION_DENIED:
    case SSH_FX_WRITE_PROTECT:
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_FX_WRITE_PROTECT`

```
    case SSH_FX_PERMISSION_DENIED:
    case SSH_FX_WRITE_PROTECT:
      return CURLE_REMOTE_ACCESS_DENIED;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_HOSTKEY`

```
    "SSH_S_STARTUP",
    "SSH_HOSTKEY",
    "SSH_AUTHLIST",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_INIT`

```
    "SSH_STOP",
    "SSH_INIT",
    "SSH_S_STARTUP",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_KEYTYPE_DSS`

```
          break;
        case SSH_KEYTYPE_DSS:
          knownkey.keytype = CURLKHTYPE_DSS;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_KEYTYPE_ECDSA`

```
          break;
        case SSH_KEYTYPE_ECDSA:
        case SSH_KEYTYPE_ECDSA_P256:
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_KEYTYPE_ECDSA_P256`

```
        case SSH_KEYTYPE_ECDSA:
        case SSH_KEYTYPE_ECDSA_P256:
        case SSH_KEYTYPE_ECDSA_P384:
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_KEYTYPE_ECDSA_P384`

```
        case SSH_KEYTYPE_ECDSA_P256:
        case SSH_KEYTYPE_ECDSA_P384:
        case SSH_KEYTYPE_ECDSA_P521:
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_KEYTYPE_ECDSA_P521`

```
        case SSH_KEYTYPE_ECDSA_P384:
        case SSH_KEYTYPE_ECDSA_P521:
          knownkey.keytype = CURLKHTYPE_ECDSA;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_KEYTYPE_ED25519`

```
          break;
        case SSH_KEYTYPE_ED25519:
          knownkey.keytype = CURLKHTYPE_ED25519;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_KEYTYPE_RSA`

```
        switch(ssh_key_type(knownhostsentry->publickey)) {
        case SSH_KEYTYPE_RSA:
          knownkey.keytype = CURLKHTYPE_RSA;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_KEYTYPE_RSA1`

```
          break;
        case SSH_KEYTYPE_RSA1:
          knownkey.keytype = CURLKHTYPE_RSA1;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_KNOWN_HOSTS_ERROR`

```
    case SSH_KNOWN_HOSTS_UNKNOWN:
    case SSH_KNOWN_HOSTS_ERROR:
      keymatch = CURLKHMATCH_MISSING;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_KNOWN_HOSTS_NOT_FOUND`

```
    case SSH_KNOWN_HOSTS_OTHER:
    case SSH_KNOWN_HOSTS_NOT_FOUND:
    case SSH_KNOWN_HOSTS_UNKNOWN:
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_KNOWN_HOSTS_OK`

```
    switch(vstate) {
    case SSH_KNOWN_HOSTS_OK:
      keymatch = CURLKHMATCH_OK;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_KNOWN_HOSTS_OTHER`

```
      break;
    case SSH_KNOWN_HOSTS_OTHER:
    case SSH_KNOWN_HOSTS_NOT_FOUND:
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_KNOWN_HOSTS_UNKNOWN`

```
    case SSH_KNOWN_HOSTS_NOT_FOUND:
    case SSH_KNOWN_HOSTS_UNKNOWN:
    case SSH_KNOWN_HOSTS_ERROR:
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_LOG_PROTOCOL`

```
#if 0
      ssh_set_log_level(SSH_LOG_PROTOCOL);
#endif
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_NO_ERROR`

```
  curl_socket_t sock = conn->sock[FIRSTSOCKET];
  int rc = SSH_NO_ERROR, err;
  int seekerr = CURL_SEEKFUNC_OK;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_NO_STATE`

```
      sshc->secondCreateDirs = 0;
      sshc->nextstate = SSH_NO_STATE;
      sshc->actualcode = CURLE_OK;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_OK`

```
 *
 * Returns SSH_OK or SSH_ERROR.
 */
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_OPTIONS_COMPRESSION`

```
  if(data->set.ssh_compression) {
    rc = ssh_options_set(ssh->ssh_session, SSH_OPTIONS_COMPRESSION,
                         "zlib,zlib@openssh.com,...
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_OPTIONS_FD`

```

  rc = ssh_options_set(ssh->ssh_session, SSH_OPTIONS_FD, &sock);
  if(rc != SSH_OK) {
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_OPTIONS_HOST`

```

  rc = ssh_options_set(ssh->ssh_session, SSH_OPTIONS_HOST, conn->host.name);
  if(rc != SSH_OK) {
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_OPTIONS_KNOWNHOSTS`

```
    infof(data, "Known hosts: %s", data->set.str[STRING_SSH_KNOWNHOSTS]);
    rc = ssh_options_set(ssh->ssh_session, SSH_OPTIONS_KNOWNHOSTS,
         ...
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_OPTIONS_PORT`

```
  if(conn->remote_port) {
    rc = ssh_options_set(ssh->ssh_session, SSH_OPTIONS_PORT,
                         &conn->remote_port);
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_OPTIONS_USER`

```
    infof(data, "User: %s", conn->user);
    rc = ssh_options_set(ssh->ssh_session, SSH_OPTIONS_USER, conn->user);
    if(rc != SSH_OK) {
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_PUBLICKEY_HASH_MD5`

```

    rc = ssh_get_publickey_hash(pubkey, SSH_PUBLICKEY_HASH_MD5,
                                &hash, &hlen);
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_QUIT`

```

    case SSH_QUIT:
    default:
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_READ_PENDING`

```
    int dir = ssh_get_poll_flags(sshc->ssh_session);
    if(dir & SSH_READ_PENDING) {
      /* translate the libssh define bits into our own bit defin...
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SCP_CHANNEL_FREE`

```
    "SSH_SCP_WAIT_CLOSE",
    "SSH_SCP_CHANNEL_FREE",
    "SSH_SESSION_DISCONNECT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SCP_DONE`

```
    "SSH_SCP_DOWNLOAD",
    "SSH_SCP_DONE",
    "SSH_SCP_SEND_EOF",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SCP_DOWNLOAD`

```
    "SSH_SCP_UPLOAD_INIT",
    "SSH_SCP_DOWNLOAD_INIT",
    "SSH_SCP_DOWNLOAD",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SCP_DOWNLOAD_INIT`

```
    "SSH_SCP_UPLOAD_INIT",
    "SSH_SCP_DOWNLOAD_INIT",
    "SSH_SCP_DOWNLOAD",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SCP_READ`

```
        sshc->scp_session =
          ssh_scp_new(sshc->ssh_session, SSH_SCP_READ, protop->path);
        state(data, SSH_SCP_DOWNLOAD_INIT);
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SCP_REQUEST_NEWFILE`

```
        rc = ssh_scp_pull_request(sshc->scp_session);
        if(rc != SSH_SCP_REQUEST_NEWFILE) {
          err_msg = ssh_get_error(sshc->ssh_session)...
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SCP_SEND_EOF`

```
    "SSH_SCP_DONE",
    "SSH_SCP_SEND_EOF",
    "SSH_SCP_WAIT_EOF",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SCP_TRANS_INIT`

```
    "SSH_SFTP_SHUTDOWN",
    "SSH_SCP_TRANS_INIT",
    "SSH_SCP_UPLOAD_INIT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SCP_UPLOAD_INIT`

```
    "SSH_SCP_TRANS_INIT",
    "SSH_SCP_UPLOAD_INIT",
    "SSH_SCP_DOWNLOAD_INIT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SCP_WAIT_CLOSE`

```
    "SSH_SCP_WAIT_EOF",
    "SSH_SCP_WAIT_CLOSE",
    "SSH_SCP_CHANNEL_FREE",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SCP_WAIT_EOF`

```
    "SSH_SCP_SEND_EOF",
    "SSH_SCP_WAIT_EOF",
    "SSH_SCP_WAIT_CLOSE",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SCP_WRITE`

```
        sshc->scp_session =
          ssh_scp_new(sshc->ssh_session, SSH_SCP_WRITE, protop->path);
        state(data, SSH_SCP_UPLOAD_INIT);
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SERVER_FILE_NOT_FOUND`

```
      break;
    case SSH_SERVER_FILE_NOT_FOUND:
    case SSH_SERVER_NOT_KNOWN:
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SERVER_KNOWN_OK`

```
    switch(vstate) {
    case SSH_SERVER_KNOWN_OK:
      keymatch = CURLKHMATCH_OK;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SERVER_NOT_KNOWN`

```
    case SSH_SERVER_FILE_NOT_FOUND:
    case SSH_SERVER_NOT_KNOWN:
      keymatch = CURLKHMATCH_MISSING;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SESSION_DISCONNECT`

```
    "SSH_SCP_CHANNEL_FREE",
    "SSH_SESSION_DISCONNECT",
    "SSH_SESSION_FREE",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SESSION_FREE`

```
    "SSH_SESSION_DISCONNECT",
    "SSH_SESSION_FREE",
    "QUIT"
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_CLOSE`

```
    "SSH_SFTP_DOWNLOAD_STAT",
    "SSH_SFTP_CLOSE",
    "SSH_SFTP_SHUTDOWN",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_CREATE_DIRS`

```
    "SSH_SFTP_UPLOAD_INIT",
    "SSH_SFTP_CREATE_DIRS_INIT",
    "SSH_SFTP_CREATE_DIRS",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_CREATE_DIRS_INIT`

```
    "SSH_SFTP_UPLOAD_INIT",
    "SSH_SFTP_CREATE_DIRS_INIT",
    "SSH_SFTP_CREATE_DIRS",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_CREATE_DIRS_MKDIR`

```
    "SSH_SFTP_CREATE_DIRS",
    "SSH_SFTP_CREATE_DIRS_MKDIR",
    "SSH_SFTP_READDIR_INIT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_DOWNLOAD_INIT`

```
    "SSH_SFTP_READDIR_DONE",
    "SSH_SFTP_DOWNLOAD_INIT",
    "SSH_SFTP_DOWNLOAD_STAT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_DOWNLOAD_STAT`

```
    "SSH_SFTP_DOWNLOAD_INIT",
    "SSH_SFTP_DOWNLOAD_STAT",
    "SSH_SFTP_CLOSE",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_FILETIME`

```
    "SSH_SFTP_GETINFO",
    "SSH_SFTP_FILETIME",
    "SSH_SFTP_TRANS_INIT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_GETINFO`

```
    "SSH_SFTP_QUOTE_STATVFS",
    "SSH_SFTP_GETINFO",
    "SSH_SFTP_FILETIME",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_INIT`

```
    "SSH_AUTH_DONE",
    "SSH_SFTP_INIT",
    "SSH_SFTP_REALPATH",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_NEXT_QUOTE`

```
    "SSH_SFTP_QUOTE",
    "SSH_SFTP_NEXT_QUOTE",
    "SSH_SFTP_QUOTE_STAT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_POSTQUOTE_INIT`

```
    "SSH_SFTP_QUOTE_INIT",
    "SSH_SFTP_POSTQUOTE_INIT",
    "SSH_SFTP_QUOTE",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_QUOTE`

```
    "SSH_SFTP_REALPATH",
    "SSH_SFTP_QUOTE_INIT",
    "SSH_SFTP_POSTQUOTE_INIT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_QUOTE_INIT`

```
    "SSH_SFTP_REALPATH",
    "SSH_SFTP_QUOTE_INIT",
    "SSH_SFTP_POSTQUOTE_INIT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_QUOTE_MKDIR`

```
    "SSH_SFTP_QUOTE_SYMLINK",
    "SSH_SFTP_QUOTE_MKDIR",
    "SSH_SFTP_QUOTE_RENAME",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_QUOTE_RENAME`

```
    "SSH_SFTP_QUOTE_MKDIR",
    "SSH_SFTP_QUOTE_RENAME",
    "SSH_SFTP_QUOTE_RMDIR",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_QUOTE_RMDIR`

```
    "SSH_SFTP_QUOTE_RENAME",
    "SSH_SFTP_QUOTE_RMDIR",
    "SSH_SFTP_QUOTE_UNLINK",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_QUOTE_SETSTAT`

```
    "SSH_SFTP_QUOTE_STAT",
    "SSH_SFTP_QUOTE_SETSTAT",
    "SSH_SFTP_QUOTE_SYMLINK",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_QUOTE_STAT`

```
    "SSH_SFTP_NEXT_QUOTE",
    "SSH_SFTP_QUOTE_STAT",
    "SSH_SFTP_QUOTE_SETSTAT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_QUOTE_STATVFS`

```
    "SSH_SFTP_QUOTE_UNLINK",
    "SSH_SFTP_QUOTE_STATVFS",
    "SSH_SFTP_GETINFO",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_QUOTE_SYMLINK`

```
    "SSH_SFTP_QUOTE_SETSTAT",
    "SSH_SFTP_QUOTE_SYMLINK",
    "SSH_SFTP_QUOTE_MKDIR",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_QUOTE_UNLINK`

```
    "SSH_SFTP_QUOTE_RMDIR",
    "SSH_SFTP_QUOTE_UNLINK",
    "SSH_SFTP_QUOTE_STATVFS",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_READDIR`

```
    "SSH_SFTP_CREATE_DIRS_MKDIR",
    "SSH_SFTP_READDIR_INIT",
    "SSH_SFTP_READDIR",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_READDIR_BOTTOM`

```
    "SSH_SFTP_READDIR_LINK",
    "SSH_SFTP_READDIR_BOTTOM",
    "SSH_SFTP_READDIR_DONE",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_READDIR_DONE`

```
    "SSH_SFTP_READDIR_BOTTOM",
    "SSH_SFTP_READDIR_DONE",
    "SSH_SFTP_DOWNLOAD_INIT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_READDIR_INIT`

```
    "SSH_SFTP_CREATE_DIRS_MKDIR",
    "SSH_SFTP_READDIR_INIT",
    "SSH_SFTP_READDIR",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_READDIR_LINK`

```
    "SSH_SFTP_READDIR",
    "SSH_SFTP_READDIR_LINK",
    "SSH_SFTP_READDIR_BOTTOM",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_REALPATH`

```
    "SSH_SFTP_INIT",
    "SSH_SFTP_REALPATH",
    "SSH_SFTP_QUOTE_INIT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_SHUTDOWN`

```
    "SSH_SFTP_CLOSE",
    "SSH_SFTP_SHUTDOWN",
    "SSH_SCP_TRANS_INIT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_TRANS_INIT`

```
    "SSH_SFTP_FILETIME",
    "SSH_SFTP_TRANS_INIT",
    "SSH_SFTP_UPLOAD_INIT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SFTP_UPLOAD_INIT`

```
    "SSH_SFTP_TRANS_INIT",
    "SSH_SFTP_UPLOAD_INIT",
    "SSH_SFTP_CREATE_DIRS_INIT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_STOP`

```
  static const char *const names[] = {
    "SSH_STOP",
    "SSH_INIT",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_STRING_FREE_CHAR`

```
/* A recent macro provided by libssh. Or make our own. */
#ifndef SSH_STRING_FREE_CHAR
#define SSH_STRING_FREE_CHAR(x)                 \
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_SUPPRESS_DEPRECATED`

```
/* in 0.10.0 or later, ignore deprecated warnings */
#define SSH_SUPPRESS_DEPRECATED
#include <libssh/libssh.h>
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_S_IFLNK`

```
#endif
#ifndef SSH_S_IFLNK
#define SSH_S_IFLNK  0120000
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_S_IFMT`

```
/* These stat values may not be the same as the user's S_IFMT / S_IFLNK */
#ifndef SSH_S_IFMT
#define SSH_S_IFMT   00170000
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_S_STARTUP`

```
    "SSH_INIT",
    "SSH_S_STARTUP",
    "SSH_HOSTKEY",
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_VERSION_INT`

```

#if LIBSSH_VERSION_INT >= SSH_VERSION_INT(0,9,0)
  struct ssh_knownhosts_entry *knownhostsentry = NULL;
```

[↑ Back to docs](libssh_c_docs.md)

### `SSH_WRITE_PENDING`

```
    }
    else if(dir & SSH_WRITE_PENDING) {
      conn->waitfor = KEEP_SEND;
```

[↑ Back to docs](libssh_c_docs.md)

### `STRING_SSH_HOST_PUBLIC_KEY_MD5`

```
/* Multiple options:
 * 1. data->set.str[STRING_SSH_HOST_PUBLIC_KEY_MD5] is set with an MD5
 *    hash (90s style auth, not sure we should have it her...
```

[↑ Back to docs](libssh_c_docs.md)

### `STRING_SSH_KNOWNHOSTS`

```

  if(data->set.str[STRING_SSH_KNOWNHOSTS]) {

```

[↑ Back to docs](libssh_c_docs.md)

### `STRING_SSH_PRIVATE_KEY`

```
       * (2) use the "default" keys. */
      if(data->set.str[STRING_SSH_PRIVATE_KEY]) {
        if(sshc->pubkey && !data->set.ssl.key_passwd) {
```

[↑ Back to docs](libssh_c_docs.md)

### `STRING_SSH_PUBLIC_KEY`

```

  if(data->set.str[STRING_SSH_PUBLIC_KEY]) {
    rc = ssh_pki_import_pubkey_file(data->set.str[STRING_SSH_PUBLIC_KEY],
```

[↑ Back to docs](libssh_c_docs.md)

### `S_IFLNK`

```

/* These stat values may not be the same as the user's S_IFMT / S_IFLNK */
#ifndef SSH_S_IFMT
```

[↑ Back to docs](libssh_c_docs.md)

### `S_IFMT`

```

/* These stat values may not be the same as the user's S_IFMT / S_IFLNK */
#ifndef SSH_S_IFMT
```

[↑ Back to docs](libssh_c_docs.md)

### `Schneider`

```
 * Authors: Nikos Mavrogiannopoulos, Tomas Mraz, Stanislav Zidek,
 *          Robert Kolcun, Andreas Schneider
 *
```

[↑ Back to docs](libssh_c_docs.md)

### `Section`

```

  /* limit the writes to the maximum specified in Section 3 of
   * https://datatracker.ietf.org/doc/html/draft-ietf-secsh-filexfer-02
```

[↑ Back to docs](libssh_c_docs.md)

### `Send`

```
      if(data->set.quote) {
        infof(data, "Sending quote commands");
        sshc->quote_item = data->set.quote;
```

[↑ Back to docs](libssh_c_docs.md)

### `Sending`

```
      if(data->set.quote) {
        infof(data, "Sending quote commands");
        sshc->quote_item = data->set.quote;
```

[↑ Back to docs](libssh_c_docs.md)

### `Set`

```

      /* Set libssh to non-blocking, since everything internally is
         non-blocking */
```

[↑ Back to docs](libssh_c_docs.md)

### `Setup`

```

    /* Setup the actual download */
    if(data->req.size == 0) {
```

[↑ Back to docs](libssh_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](libssh_c_docs.md)

### `Stanislav`

```
 *
 * Authors: Nikos Mavrogiannopoulos, Tomas Mraz, Stanislav Zidek,
 *          Robert Kolcun, Andreas Schneider
```

[↑ Back to docs](libssh_c_docs.md)

### `State`

```
/*
 * SSH State machine related code
 */
```

[↑ Back to docs](libssh_c_docs.md)

### `Supply`

```
  if(!cp) {
    failf(data, "Syntax error in SFTP command. Supply parameter(s)");
    state(data, SSH_SFTP_CLOSE);
```

[↑ Back to docs](libssh_c_docs.md)

### `Support`

```
  /*
   * Support some of the "FTP" commands
   */
```

[↑ Back to docs](libssh_c_docs.md)

### `Syntax`

```
  if(!cp) {
    failf(data, "Syntax error in SFTP command. Supply parameter(s)");
    state(data, SSH_SFTP_CLOSE);
```

[↑ Back to docs](libssh_c_docs.md)


## T

### `TIMER_APPCONNECT`

```

      Curl_pgrsTime(data, TIMER_APPCONNECT);      /* SSH is connected */

```

[↑ Back to docs](libssh_c_docs.md)

### `TRUE`

```
 * blocking and without reaching the end. The data the pointer 'block' points
 * to will be set to TRUE if the libssh function returns SSH_AGAIN
 * me...
```

[↑ Back to docs](libssh_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](libssh_c_docs.md)

### `Then`

```
 *    hash (90s style auth, not sure we should have it here)
 * 2. data->set.ssh_keyfunc callback is set. Then we do trust on first
 *    use. We even...
```

[↑ Back to docs](libssh_c_docs.md)

### `These`

```

/* These stat values may not be the same as the user's S_IFMT / S_IFLNK */
#ifndef SSH_S_IFMT
```

[↑ Back to docs](libssh_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](libssh_c_docs.md)

### `Tomas`

```
 *
 * Authors: Nikos Mavrogiannopoulos, Tomas Mraz, Stanislav Zidek,
 *          Robert Kolcun, Andreas Schneider
```

[↑ Back to docs](libssh_c_docs.md)

### `Try`

```
      if(data->set.remote_append)
        /* Try to open for append, but create if nonexisting */
        flags = O_WRONLY|O_CREAT|O_APPEND;
```

[↑ Back to docs](libssh_c_docs.md)

### `Two`

```

      /* Two choices, (1) private key was given on CMD,
       * (2) use the "default" keys. */
```

[↑ Back to docs](libssh_c_docs.md)


## U

### `USE_LIBSSH`

```

#ifdef USE_LIBSSH

```

[↑ Back to docs](libssh_c_docs.md)

### `Unknown`

```

  failf(data, "Unknown SFTP command");
  Curl_safefree(sshc->quote_path1);
```

[↑ Back to docs](libssh_c_docs.md)

### `User`

```
  if(conn->user && conn->user[0] != '\0') {
    infof(data, "User: %s", conn->user);
    rc = ssh_options_set(ssh->ssh_session, SSH_OPTIONS_USER, conn...
```

[↑ Back to docs](libssh_c_docs.md)


## W

### `WAITPERFORM`

```
/* called by the multi interface to figure out what socket(s) to wait for and
   for what actions in the DO_DONE, PERFORM and WAITPERFORM states */
st...
```

[↑ Back to docs](libssh_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](libssh_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](libssh_c_docs.md)

### `Work`

```
      /*
       * Work on getting the specified file
       */
```

[↑ Back to docs](libssh_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](libssh_c_docs.md)


## Z

### `ZERO_NULL`

```
  scp_done,                     /* done */
  ZERO_NULL,                    /* do_more */
  myssh_connect,                /* connect_it */
```

[↑ Back to docs](libssh_c_docs.md)

### `Zidek`

```
 *
 * Authors: Nikos Mavrogiannopoulos, Tomas Mraz, Stanislav Zidek,
 *          Robert Kolcun, Andreas Schneider
```

[↑ Back to docs](libssh_c_docs.md)


## _

### `_receiving_`

```

    /* we want to use the _receiving_ function even when the socket turns
       out writableable as the underlying libssh recv function will deal
```

[↑ Back to docs](libssh_c_docs.md)

### `_sending_`

```

      /* we want to use the _sending_ function even when the socket turns
         out readable as the underlying libssh sftp send function will deal
```

[↑ Back to docs](libssh_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
