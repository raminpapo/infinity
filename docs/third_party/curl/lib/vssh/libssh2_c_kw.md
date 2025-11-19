# Keywords Index: libssh2.c

**Source:** `third_party/curl/lib/vssh/libssh2.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](libssh2_c_docs.md)

### `API`

```
    "SSH_AUTH_KEY",
    "SSH_AUTH_GSSAPI",
    "SSH_AUTH_DONE",
```

[↑ Back to docs](libssh2_c_docs.md)

### `Abort`

```
        /*
         * Abort if failure was not that the dir already exists or the
         * permission was denied (creation might succeed further dow...
```

[↑ Back to docs](libssh2_c_docs.md)

### `After`

```
      /* Check if nextstate is set and move .nextstate could be POSTQUOTE_INIT
         After nextstate is executed, the control should come back to
 ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Agent`

```
        sshc->authed = TRUE;
        infof(data, "Agent based authentication successful");
        state(data, SSH_AUTH_DONE);
```

[↑ Back to docs](libssh2_c_docs.md)

### `Ask`

```

        /* Ask the callback how to behave */
        Curl_set_in_callback(data, true);
```

[↑ Back to docs](libssh2_c_docs.md)

### `Attempt`

```
          Curl_safefree(sshc->quote_path2);
          failf(data, "Attempt to get SFTP stats failed: %s",
                sftp_libssh2_strerror(sftper...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Authentication`

```
    case SSH_AUTH_KEY:
      /* Authentication failed. Continue with keyboard-interactive now. */
      rc = libssh2_userauth_keyboard_interactive_ex(...
```

[↑ Back to docs](libssh2_c_docs.md)

### `ability`

```
/*
 * Earlier libssh2 versions did not have the ability to seek to 64-bit
 * positions with 32-bit size_t.
```

[↑ Back to docs](libssh2_c_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](libssh2_c_docs.md)

### `aborted`

```
    case SSH_SESSION_DISCONNECT:
      /* during weird times when we have been prematurely aborted, the channel
         is still alive when we reach ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `aborts`

```
         can, the command will be allowed to fail without it causing any
         aborts or cancels etc. It will cause libcurl to act as if the comman...
```

[↑ Back to docs](libssh2_c_docs.md)

### `about`

```
        else {
          /* To ponder about: should really the lib be messing about with the
             HOME environment variable etc? */
```

[↑ Back to docs](libssh2_c_docs.md)

### `abs`

```
             LIBSSH2_USERAUTH_KBDINT_RESPONSE *responses,
             void **abstract)
{
```

[↑ Back to docs](libssh2_c_docs.md)

### `abstract`

```
             LIBSSH2_USERAUTH_KBDINT_RESPONSE *responses,
             void **abstract)
{
```

[↑ Back to docs](libssh2_c_docs.md)

### `accepted`

```
          sshc->authed = TRUE;
          infof(data, "SSH user accepted with no authentication");
          state(data, SSH_AUTH_DONE);
```

[↑ Back to docs](libssh2_c_docs.md)

### `acceptfail`

```
      char *cmd = sshc->quote_item->data;
      sshc->acceptfail = FALSE;

```

[↑ Back to docs](libssh2_c_docs.md)

### `according`

```
           out readable as the underlying libssh2 sftp send function will deal
           with both accordingly */
        data->state.select_bits = C...
```

[↑ Back to docs](libssh2_c_docs.md)

### `accordingly`

```
           out readable as the underlying libssh2 sftp send function will deal
           with both accordingly */
        data->state.select_bits = C...
```

[↑ Back to docs](libssh2_c_docs.md)

### `act`

```
             LIBSSH2_USERAUTH_KBDINT_RESPONSE *responses,
             void **abstract)
{
```

[↑ Back to docs](libssh2_c_docs.md)

### `action`

```
    /* This is the last step in the SFTP connect phase. Do note that while
       we get the homedir here, we get the "workingpath" in the DO action
 ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `actions`

```
/* called by the multi interface to figure out what socket(s) to wait for and
   for what actions in the DO_DONE, PERFORM and WAITPERFORM states */
st...
```

[↑ Back to docs](libssh2_c_docs.md)

### `actual`

```
      /* DEFER means bail out but keep the SSH_HOSTKEY state */
      result = sshc->actualcode = CURLE_PEER_FAILED_VERIFICATION;
      break;
```

[↑ Back to docs](libssh2_c_docs.md)

### `actualcode`

```
      /* DEFER means bail out but keep the SSH_HOSTKEY state */
      result = sshc->actualcode = CURLE_PEER_FAILED_VERIFICATION;
      break;
```

[↑ Back to docs](libssh2_c_docs.md)

### `actuallyread`

```

            size_t actuallyread;
            Curl_set_in_callback(data, true);
```

[↑ Back to docs](libssh2_c_docs.md)

### `add`

```
#include "parsedate.h" /* for the week day and month names */
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
#include "strtoofft.h"
```

[↑ Back to docs](libssh2_c_docs.md)

### `added`

```
#if LIBSSH2_VERSION_NUM >= 0x010206
/* libssh2_sftp_statvfs and friends were added in 1.2.6 */
#define HAS_STATVFS_SUPPORT 1
```

[↑ Back to docs](libssh2_c_docs.md)

### `adding`

```
        if(addrc)
          infof(data, "WARNING: adding the known host %s failed",
                conn->host.name);
```

[↑ Back to docs](libssh2_c_docs.md)

### `addrc`

```
           anyway so we add it in memory */
        int addrc = libssh2_knownhost_add(sshc->kh,
                                          conn->host.n...
```

[↑ Back to docs](libssh2_c_docs.md)

### `advantage`

```
 * function is used to figure out in what direction and stores this info so
 * that the multi interface can take advantage of it. Make sure to call th...
```

[↑ Back to docs](libssh2_c_docs.md)

### `after`

```
#ifdef HAVE_LIBSSH2_AGENT_API
      /* as prev_identity evolves only after an identity user auth finished we
         can safely request it again as l...
```

[↑ Back to docs](libssh2_c_docs.md)

### `again`

```
  if(data->set.str[STRING_SSH_KNOWNHOSTS]) {
    /* we are asked to verify the host against a file */
    struct connectdata *conn = data->conn;
```

[↑ Back to docs](libssh2_c_docs.md)

### `against`

```
  if(data->set.str[STRING_SSH_KNOWNHOSTS]) {
    /* we are asked to verify the host against a file */
    struct connectdata *conn = data->conn;
```

[↑ Back to docs](libssh2_c_docs.md)

### `agent`

```
  (void)abstract; /* arg not used */
  if(ptr) /* ssh2 agent sometimes call free with null ptr */
    free(ptr);
```

[↑ Back to docs](libssh2_c_docs.md)

### `alive`

```
      /* during weird times when we have been prematurely aborted, the channel
         is still alive when we reach this state and we MUST kill the c...
```

[↑ Back to docs](libssh2_c_docs.md)

### `all`

```
static const char *sftp_libssh2_strerror(unsigned long err);
static LIBSSH2_ALLOC_FUNC(my_libssh2_malloc);
static LIBSSH2_REALLOC_FUNC(my_libssh2_real...
```

[↑ Back to docs](libssh2_c_docs.md)

### `allocations`

```
  /* libcurl MUST to set custom memory functions so that the kbd_callback
     function's memory allocations can be properly freed */
  sshc->ssh_sess...
```

[↑ Back to docs](libssh2_c_docs.md)

### `allow`

```

  /* we only allow perfect matches, and we reject everything else */
  return (match != CURLKHMATCH_OK)?CURLKHSTAT_REJECT:CURLKHSTAT_FINE;
```

[↑ Back to docs](libssh2_c_docs.md)

### `allowed`

```
      /* if a command starts with an asterisk, which a legal SFTP command never
         can, the command will be allowed to fail without it causing a...
```

[↑ Back to docs](libssh2_c_docs.md)

### `allows`

```
/* The SSH session is associated with the *CONNECTION* but the callback user
 * pointer is an easy handle pointer. This function allows us to reassign...
```

[↑ Back to docs](libssh2_c_docs.md)

### `already`

```
  else {
    /* as we already matched, we skip the check for known hosts */
    return CURLE_OK;
```

[↑ Back to docs](libssh2_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](libssh2_c_docs.md)

### `always`

```
       * NB: As soon as we have provided a username to an openssh server we
       * must never change it later. Thus, always specify the correct user...
```

[↑ Back to docs](libssh2_c_docs.md)

### `amount`

```
      if(data->state.resume_from > 0) {
        /* Let's read off the proper amount of bytes from the input. */
        if(data->set.seek_func) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](libssh2_c_docs.md)

### `any`

```
        /*
         * if any of the LIBSSH2_KNOWNHOST_CHECK_* defines and the
         * curl_khmatch enum are ever modified, we need to introduce a
```

[↑ Back to docs](libssh2_c_docs.md)

### `anything`

```

        /* since we do not really wait for anything at this point, we want the
           state machine to move on as soon as possible so we set a ve...
```

[↑ Back to docs](libssh2_c_docs.md)

### `anyway`

```
        /* the found host+key did not match but has been told to be fine
           anyway so we add it in memory */
        int addrc = libssh2_known...
```

[↑ Back to docs](libssh2_c_docs.md)

### `anyways`

```
          /* old libssh2 which cannot correctly remove unsupported methods due
           * to bug in src/kex.c or does not support the new methods an...
```

[↑ Back to docs](libssh2_c_docs.md)

### `appearance`

```
  switch(err) {
    /* Ordered by order of appearance in libssh2.h */
    case LIBSSH2_ERROR_NONE:
```

[↑ Back to docs](libssh2_c_docs.md)

### `append`

```

      if(data->set.remote_append)
        /* Try to open for append, but create if nonexisting */
```

[↑ Back to docs](libssh2_c_docs.md)


## B

### `BLOCKING`

```

/* BLOCKING, but the function is using the state machine so the only reason
   this is still blocking is that the multi interface code has no support...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Bad`

```
        else
          failf(data, "Syntax error: Bad first parameter to '%s'", cmd);
        state(data, SSH_SFTP_CLOSE);
```

[↑ Back to docs](libssh2_c_docs.md)

### `Before`

```

    /* Before we authenticate we check the hostkey's sha256 fingerprint
     * against a known fingerprint, if available.
```

[↑ Back to docs](libssh2_c_docs.md)


## C

### `CLIENTWRITE_BODY`

```
        if(data->set.list_only) {
          result = Curl_client_write(data, CLIENTWRITE_BODY,
                                     sshp->readdir_file...
```

[↑ Back to docs](libssh2_c_docs.md)

### `CLIENTWRITE_HEADER`

```
           using ordinary FTP. */
        result = Curl_client_write(data, CLIENTWRITE_HEADER, tmp, strlen(tmp));
        free(tmp);
```

[↑ Back to docs](libssh2_c_docs.md)

### `CONNECT`

```
    case LIBSSH2_ERROR_SOCKET_NONE:
      return CURLE_COULDNT_CONNECT;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CONNECTION`

```

    case LIBSSH2_FX_NO_CONNECTION:
      return "Not connected to SFTP server";
```

[↑ Back to docs](libssh2_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
      if(Curl_pgrsUpdate(data))
        return CURLE_ABORTED_BY_CALLBACK;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_AGAIN`

```
    case LIBSSH2_ERROR_EAGAIN:
      return CURLE_AGAIN;
  }
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_BAD_DOWNLOAD_RESUME`

```
              failf(data, "Bad file size (%" CURL_FORMAT_CURL_OFF_T ")", size);
              return CURLE_BAD_DOWNLOAD_RESUME;
            }
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
    case LIBSSH2_ERROR_SOCKET_NONE:
      return CURLE_COULDNT_CONNECT;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_FAILED_INIT`

```
        state(data, SSH_SESSION_FREE);
        sshc->actualcode = CURLE_FAILED_INIT;
        break;
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_FTP_COULDNT_USE_REST`

```
            failf(data, "Could not seek stream");
            return CURLE_FTP_COULDNT_USE_REST;
          }
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
    case LIBSSH2_ERROR_PASSWORD_EXPIRED:
      return CURLE_LOGIN_DENIED;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_OK`

```
    case LIBSSH2_FX_OK:
      return CURLE_OK;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
    case LIBSSH2_ERROR_TIMEOUT:
      return CURLE_OPERATION_TIMEDOUT;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    case LIBSSH2_ERROR_ALLOC:
      return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
    case LIBSSH2_ERROR_PUBLICKEY_UNVERIFIED:
      return CURLE_PEER_FAILED_VERIFICATION;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_QUOTE_ERROR`

```
    case LIBSSH2_FX_DIR_NOT_EMPTY:
      return CURLE_QUOTE_ERROR;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_RANGE_ERROR`

```
          if(from_t == CURL_OFFT_FLOW)
            return CURLE_RANGE_ERROR;
          while(*ptr && (ISBLANK(*ptr) || (*ptr == '-')))
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_REMOTE_ACCESS_DENIED`

```
    case LIBSSH2_FX_LOCK_CONFlICT:
      return CURLE_REMOTE_ACCESS_DENIED;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_REMOTE_DISK_FULL`

```
    case LIBSSH2_FX_QUOTA_EXCEEDED:
      return CURLE_REMOTE_DISK_FULL;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_REMOTE_FILE_EXISTS`

```
    case LIBSSH2_FX_FILE_ALREADY_EXISTS:
      return CURLE_REMOTE_FILE_EXISTS;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_REMOTE_FILE_NOT_FOUND`

```
    case LIBSSH2_FX_NO_SUCH_PATH:
      return CURLE_REMOTE_FILE_NOT_FOUND;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_SEND_ERROR`

```
    case LIBSSH2_ERROR_SOCKET_SEND:
      return CURLE_SEND_ERROR;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_SSH`

```

  return CURLE_SSH;
}
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLE_UPLOAD_FAILED`

```
          failf(data, "SCP requires a known file size for upload");
          sshc->actualcode = CURLE_UPLOAD_FAILED;
          state(data, SSH_SCP_CH...
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLINFO_DATA_IN`

```
    return -1; /* generic error */
  Curl_debug(data, CURLINFO_DATA_IN, (char *)buffer, (size_t)nread);
  return nread;
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLINFO_DATA_OUT`

```
    return -1; /* error */
  Curl_debug(data, CURLINFO_DATA_OUT, (char *)buffer, nwrite);
  return (ssize_t)nwrite;
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLINFO_HEADER_IN`

```
        Curl_debug(data, CURLINFO_HEADER_OUT, (char *)"PWD\n", 4);
        Curl_debug(data, CURLINFO_HEADER_IN, tmp, strlen(tmp));

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLINFO_HEADER_OUT`

```
        }
        Curl_debug(data, CURLINFO_HEADER_OUT, (char *)"PWD\n", 4);
        Curl_debug(data, CURLINFO_HEADER_IN, tmp, strlen(tmp));
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLKHMATCH_OK`

```
  /* we only allow perfect matches, and we reject everything else */
  return (match != CURLKHMATCH_OK)?CURLKHSTAT_REJECT:CURLKHSTAT_FINE;
}
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLKHSTAT_DEFER`

```
      FALLTHROUGH();
    case CURLKHSTAT_DEFER:
      /* DEFER means bail out but keep the SSH_HOSTKEY state */
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLKHSTAT_FINE`

```
  /* we only allow perfect matches, and we reject everything else */
  return (match != CURLKHMATCH_OK)?CURLKHSTAT_REJECT:CURLKHSTAT_FINE;
}
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLKHSTAT_FINE_ADD_TO_FILE`

```
    case CURLKHSTAT_FINE:
    case CURLKHSTAT_FINE_ADD_TO_FILE:
      /* proceed */
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLKHSTAT_FINE_REPLACE`

```
      break;
    case CURLKHSTAT_FINE_REPLACE:
      /* remove old host+key that does not match */
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLKHSTAT_REJECT`

```
  /* we only allow perfect matches, and we reject everything else */
  return (match != CURLKHMATCH_OK)?CURLKHSTAT_REJECT:CURLKHSTAT_FINE;
}
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLKHTYPE_DSS`

```
  case LIBSSH2_HOSTKEY_TYPE_DSS:
    keytype = CURLKHTYPE_DSS;
    break;
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLKHTYPE_ECDSA`

```
  case LIBSSH2_HOSTKEY_TYPE_ECDSA_256:
    keytype = CURLKHTYPE_ECDSA;
    break;
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLKHTYPE_ED25519`

```
  case LIBSSH2_HOSTKEY_TYPE_ED25519:
    keytype = CURLKHTYPE_ED25519;
    break;
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLKHTYPE_RSA`

```
  case LIBSSH2_HOSTKEY_TYPE_RSA:
    keytype = CURLKHTYPE_RSA;
    break;
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLKHTYPE_UNKNOWN`

```
{
  enum curl_khtype keytype = CURLKHTYPE_UNKNOWN;
  switch(sshkeytype) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLPROTO_SCP`

```
  PORT_SSH,                             /* defport */
  CURLPROTO_SCP,                        /* protocol */
  CURLPROTO_SCP,                        /...
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLPROTO_SFTP`

```
  PORT_SSH,                             /* defport */
  CURLPROTO_SFTP,                       /* protocol */
  CURLPROTO_SFTP,                       /...
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLPROXY_HTTPS`

```
#ifndef CURL_DISABLE_PROXY
  if(conn->http_proxy.proxytype == CURLPROXY_HTTPS) {
    /*
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLSSH_AUTH_AGENT`

```
#ifdef HAVE_LIBSSH2_AGENT_API
      if((data->set.ssh_auth_types & CURLSSH_AUTH_AGENT)
         && (strstr(sshc->authlist, "publickey") != NULL)) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLSSH_AUTH_HOST`

```
    case SSH_AUTH_HOST_INIT:
      if((data->set.ssh_auth_types & CURLSSH_AUTH_HOST) &&
         (strstr(sshc->authlist, "hostbased") != NULL)) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLSSH_AUTH_KEYBOARD`

```
    case SSH_AUTH_KEY_INIT:
      if((data->set.ssh_auth_types & CURLSSH_AUTH_KEYBOARD)
         && (strstr(sshc->authlist, "keyboard-interactive") !=...
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLSSH_AUTH_PASSWORD`

```
    case SSH_AUTH_PASS_INIT:
      if((data->set.ssh_auth_types & CURLSSH_AUTH_PASSWORD) &&
         (strstr(sshc->authlist, "password") != NULL)) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLSSH_AUTH_PUBLICKEY`

```

      if((data->set.ssh_auth_types & CURLSSH_AUTH_PUBLICKEY) &&
         (strstr(sshc->authlist, "publickey") != NULL)) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_CSELECT_IN`

```
       with both accordingly */
    data->state.select_bits = CURL_CSELECT_IN;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_CSELECT_OUT`

```
           with both accordingly */
        data->state.select_bits = CURL_CSELECT_OUT;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#ifndef CURL_DISABLE_PROXY
static ssize_t ssh_tls_recv(libssh2_socket_t sock, void *buffer,
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
  struct ssh_conn *sshc = &conn->proto.sshc;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
            if(size < 0) {
              failf(data, "Bad file size (%" CURL_FORMAT_CURL_OFF_T ")", size);
              return CURLE_BAD_DOWNLOAD_RES...
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_LIBSSH2_DEBUG`

```

/* #define CURL_LIBSSH2_DEBUG */

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_LIBSSH2_VERSION`

```
{
  (void)msnprintf(buffer, buflen, "libssh2/%s", CURL_LIBSSH2_VERSION);
}
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_LIBSSH2_VFS_SIZE_MASK`

```
        #ifdef _MSC_VER
        #define CURL_LIBSSH2_VFS_SIZE_MASK "I64u"
        #else
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_OFFT_FLOW`

```
          from_t = curlx_strtoofft(data->state.range, &ptr, 10, &from);
          if(from_t == CURL_OFFT_FLOW)
            return CURLE_RANGE_ERROR;
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_OFFT_INVAL`

```
            return CURLE_RANGE_ERROR;
          if((to_t == CURL_OFFT_INVAL) /* no "to" value given */
             || (to >= size)) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_OFF_T_MAX`

```
          else {
            if((to - from) == CURL_OFF_T_MAX)
              return CURLE_RANGE_ERROR;
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_READFUNC_ABORT`

```
              /* this checks for greater-than only to make sure that the
                 CURL_READFUNC_ABORT return code still aborts */
            ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_SEEKFUNC_CANTSEEK`

```

          if(seekerr != CURL_SEEKFUNC_CANTSEEK) {
            failf(data, "Could not seek stream");
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_SEEKFUNC_OK`

```
  unsigned long sftperr;
  int seekerr = CURL_SEEKFUNC_OK;
  size_t readdir_len;
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_SOCKET_BAD`

```
      conn->sockfd = sock;
      conn->writesockfd = CURL_SOCKET_BAD;

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_XFER_RECV`

```
    }
    Curl_xfer_setup1(data, CURL_XFER_RECV, data->req.size, FALSE);

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURL_XFER_SEND`

```
      /* upload data */
      Curl_xfer_setup1(data, CURL_XFER_SEND, -1, FALSE);

```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLcode`

```
static LIBSSH2_FREE_FUNC(my_libssh2_free);
static CURLcode ssh_force_knownhost_key_type(struct Curl_easy *data);
static CURLcode ssh_connect(struct Cu...
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURLofft`

```
          char *ptr2;
          CURLofft to_t;
          CURLofft from_t;
```

[↑ Back to docs](libssh2_c_docs.md)

### `CURRENT`

```
 * pointer is an easy handle pointer. This function allows us to reassign the
 * user pointer to the *CURRENT* (new) easy handle.
 */
```

[↑ Back to docs](libssh2_c_docs.md)

### `Channel`

```
                                           &err_msg, NULL, 0);
          infof(data, "Channel failed to close: %d %s", rc, err_msg);
        }
```

[↑ Back to docs](libssh2_c_docs.md)

### `Check`

```
      /*
       * Check the supported auth types in the order I feel is most secure
       * with the requested type of authentication
```

[↑ Back to docs](libssh2_c_docs.md)

### `Clear`

```
      else
        /* Clear file before writing (normal behavior) */
        flags = LIBSSH2_FXF_WRITE|LIBSSH2_FXF_CREAT|LIBSSH2_FXF_TRUNC;
```

[↑ Back to docs](libssh2_c_docs.md)

### `Connect`

```

        /* Connect to the ssh-agent */
        /* The agent could be shared by a curl thread i believe
```

[↑ Back to docs](libssh2_c_docs.md)

### `Connection`

```
    case LIBSSH2_FX_CONNECTION_LOST:
      return "Connection to SFTP server lost";

```

[↑ Back to docs](libssh2_c_docs.md)

### `Continue`

```
    case SSH_AUTH_KEY:
      /* Authentication failed. Continue with keyboard-interactive now. */
      rc = libssh2_userauth_keyboard_interactive_ex(...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](libssh2_c_docs.md)

### `Could`

```
          if(!sshc->ssh_agent) {
            infof(data, "Could not create agent object");

```

[↑ Back to docs](libssh2_c_docs.md)

### `Creating`

```
            sftp_libssh2_error_to_CURLE(sftperr):CURLE_SSH;
          failf(data, "Creating the dir/file failed: %s",
                sftp_libssh2_str...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_base64_encode`

```
     * See libssh2_hostkey_hash documentation. */
    if(Curl_base64_encode(fingerprint, 32, &fingerprint_b64,
                          &fingerprint_...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_client_write`

```
           using ordinary FTP. */
        result = Curl_client_write(data, CLIENTWRITE_HEADER, tmp, strlen(tmp));
        free(tmp);
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_conn_is_connected`

```

  *connected = Curl_conn_is_connected(data->conn, FIRSTSOCKET);

```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_conn_recv`

```
  conn->recv[0] = ssh->tls_recv;
  result = Curl_conn_recv(data, socknum, buffer, length, &nread);
  conn->recv[0] = backup;
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_conn_send`

```
  conn->send[0] = ssh->tls_send;
  result = Curl_conn_send(data, socknum, buffer, length, &nwrite);
  conn->send[0] = backup;
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_conn_sockindex`

```
  struct ssh_conn *ssh = &conn->proto.sshc;
  int socknum = Curl_conn_sockindex(data, sock);
  (void)flags;
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_debug`

```
        }
        Curl_debug(data, CURLINFO_HEADER_OUT, (char *)"PWD\n", 4);
        Curl_debug(data, CURLINFO_HEADER_IN, tmp, strlen(tmp));
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_dyn_add`

```
        else {
          result = Curl_dyn_add(&sshp->readdir, sshp->readdir_longentry);

```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_dyn_addf`

```
              Curl_dyn_init(&sshp->readdir_link, PATH_MAX);
              result = Curl_dyn_addf(&sshp->readdir_link, "%s%s", sshp->path,
            ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_dyn_addn`

```
    case SSH_SFTP_READDIR_BOTTOM:
      result = Curl_dyn_addn(&sshp->readdir, "\n", 1);
      if(!result)
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_dyn_free`

```
      }
      Curl_dyn_free(&sshp->readdir_link);

```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_dyn_init`

```
      }
      Curl_dyn_init(&sshp->readdir, PATH_MAX * 2);
      state(data, SSH_SFTP_READDIR);
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_dyn_len`

```
                                (unsigned int)
                                  Curl_dyn_len(&sshp->readdir_link),
                                ss...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_dyn_ptr`

```
        libssh2_sftp_symlink_ex(sshc->sftp_session,
                                Curl_dyn_ptr(&sshp->readdir_link),
                               ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_dyn_reset`

```
      else {
        Curl_dyn_reset(&sshp->readdir);
        state(data, SSH_SFTP_READDIR);
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_easy`

```
static LIBSSH2_FREE_FUNC(my_libssh2_free);
static CURLcode ssh_force_knownhost_key_type(struct Curl_easy *data);
static CURLcode ssh_connect(struct Cu...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_expire`

```
           timeout here */
        Curl_expire(data, 0, EXPIRE_RUN_NOW);

```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_get_pathname`

```
       */
      result = Curl_get_pathname(&cp, &sshc->quote_path1, sshc->homedir);
      if(result) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_getdate_capped`

```
              strncasecompare(cmd, "mtime", 5)) {
        time_t date = Curl_getdate_capped(sshc->quote_path1);
        bool fail = FALSE;
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_getworkingpath`

```

      result = Curl_getworkingpath(data, sshc->homedir, &sshp->path);
      if(result) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_scp = {
  "SCP",                                /* scheme */
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_handler_scp`

```

const struct Curl_handler Curl_handler_scp = {
  "SCP",                                /* scheme */
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_handler_sftp`

```

const struct Curl_handler Curl_handler_sftp = {
  "SFTP",                               /* scheme */
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_now`

```
  CURLcode result = CURLE_OK;
  struct curltime dis = Curl_now();

```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_pgrsDone`

```

  if(Curl_pgrsDone(data))
    return CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_pgrsSetDownloadCounter`

```
  Curl_pgrsSetUploadCounter(data, 0);
  Curl_pgrsSetDownloadCounter(data, 0);
  Curl_pgrsSetUploadSize(data, -1);
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_pgrsSetDownloadSize`

```
    case SSH_SFTP_READDIR_INIT:
      Curl_pgrsSetDownloadSize(data, -1);
      if(data->req.no_body) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```

  Curl_pgrsSetUploadCounter(data, 0);
  Curl_pgrsSetDownloadCounter(data, 0);
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_pgrsSetUploadSize`

```
          data->req.size = data->state.infilesize;
          Curl_pgrsSetUploadSize(data, data->state.infilesize);
        }
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_pgrsTime`

```

      Curl_pgrsTime(data, TIMER_APPCONNECT); /* SSH is connected */

```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_pgrsUpdate`

```
    if(!disconnect) {
      if(Curl_pgrsUpdate(data))
        return CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_protocol_connect`

```
/*
 * Curl_ssh_connect() gets called from Curl_protocol_connect() to allow us to
 * do protocol-specific actions at connect-time.
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_recv`

```

static Curl_recv scp_recv, sftp_recv;
static Curl_send scp_send, sftp_send;
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_safefree`

```
            else if(stat(sshc->rsa, &sbuf)) {
              Curl_safefree(sshc->rsa);
              sshc->rsa = aprintf("%s/.ssh/id_dsa", home);
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_send`

```
static Curl_recv scp_recv, sftp_recv;
static Curl_send scp_send, sftp_send;

```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_set_in_callback`

```
        /* Ask the callback how to behave */
        Curl_set_in_callback(data, true);
        rc = func(data, knownkeyp, /* from the knownhosts file ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_sha256it`

```
    if(hostkey) {
      if(!Curl_sha256it(hash, (const unsigned char *) hostkey, len))
        fingerprint = (char *) hash;
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_sockaddr_storage`

```
#include "parsedate.h" /* for the week day and month names */
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
#include "strtoofft.h"
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_socket_check`

```
      /* wait for the socket to become ready */
      (void)Curl_socket_check(fd_read, CURL_SOCKET_BAD, fd_write,
                              left>1...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_speedcheck`

```

      result = Curl_speedcheck(data, now);
      if(result)
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_ssh_cleanup`

```

void Curl_ssh_cleanup(void)
{
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_ssh_connect`

```
/*
 * Curl_ssh_connect() gets called from Curl_protocol_connect() to allow us to
 * do protocol-specific actions at connect-time.
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_ssh_init`

```

CURLcode Curl_ssh_init(void)
{
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_ssh_version`

```

void Curl_ssh_version(char *buffer, size_t buflen)
{
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_timediff`

```
    }
    else if(Curl_timediff(now, dis) > 1000) {
      /* disconnect timeout */
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_timeleft`

```

      left = Curl_timeleft(data, NULL, FALSE);
      if(left < 0) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_xfer_setup`

```
      /* upload data */
      Curl_xfer_setup1(data, CURL_XFER_SEND, -1, FALSE);

```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_xfer_setup1`

```
      /* upload data */
      Curl_xfer_setup1(data, CURL_XFER_SEND, -1, FALSE);

```

[↑ Back to docs](libssh2_c_docs.md)

### `Curl_xfer_setup_nop`

```
      /* no data to transfer */
      Curl_xfer_setup_nop(data);
      state(data, SSH_STOP);
```

[↑ Back to docs](libssh2_c_docs.md)


## D

### `DEBUGASSERT`

```
  /* a precaution to make sure the lists are in sync */
  DEBUGASSERT(sizeof(names)/sizeof(names[0]) == SSH_LAST);

```

[↑ Back to docs](libssh2_c_docs.md)

### `DEBUGBUILD`

```
  struct ssh_conn *sshc = &conn->proto.sshc;
#if defined(DEBUGBUILD) && !defined(CURL_DISABLE_VERBOSE_STRINGS)
  /* for debug purposes */
```

[↑ Back to docs](libssh2_c_docs.md)

### `DEBUGF`

```
        sshc->actualcode = result;
        DEBUGF(infof(data, "error = %lu makes libcurl = %d",
                     sftperr, (int)result));
```

[↑ Back to docs](libssh2_c_docs.md)

### `DEFER`

```
      FALLTHROUGH();
    case CURLKHSTAT_DEFER:
      /* DEFER means bail out but keep the SSH_HOSTKEY state */
```

[↑ Back to docs](libssh2_c_docs.md)

### `DISCONNECT`

```
    "SSH_SCP_CHANNEL_FREE",
    "SSH_SESSION_DISCONNECT",
    "SSH_SESSION_FREE",
```

[↑ Back to docs](libssh2_c_docs.md)

### `DONE`

```
    "SSH_AUTH_GSSAPI",
    "SSH_AUTH_DONE",
    "SSH_SFTP_INIT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `DO_DONE`

```
/* called by the multi interface to figure out what socket(s) to wait for and
   for what actions in the DO_DONE, PERFORM and WAITPERFORM states */
st...
```

[↑ Back to docs](libssh2_c_docs.md)

### `DOing`

```

/* called from multi.c while DOing */
static CURLcode scp_doing(struct Curl_easy *data,
```

[↑ Back to docs](libssh2_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](libssh2_c_docs.md)

### `Denied`

```
      failf(data,
            "Denied establishing ssh session: sha256 fingerprint "
            "not available");
```

[↑ Back to docs](libssh2_c_docs.md)

### `Did`

```
    else {
      infof(data, "Did not find host %s in %s",
            conn->host.name, data->set.str[STRING_SSH_KNOWNHOSTS]);
```

[↑ Back to docs](libssh2_c_docs.md)

### `Directory`

```
    case LIBSSH2_FX_DIR_NOT_EMPTY:
      return "Directory not empty";

```

[↑ Back to docs](libssh2_c_docs.md)

### `Disconnect`

```
      /* disconnect timeout */
      failf(data, "Disconnect timed out");
      result = CURLE_OK;
```

[↑ Back to docs](libssh2_c_docs.md)

### `Disk`

```
    case LIBSSH2_FX_NO_SPACE_ON_FILESYSTEM:
      return "Disk full";

```

[↑ Back to docs](libssh2_c_docs.md)


## E

### `EAGAIN`

```

    case LIBSSH2_ERROR_EAGAIN:
      return CURLE_AGAIN;
```

[↑ Back to docs](libssh2_c_docs.md)

### `EOF`

```
    "SSH_SCP_DONE",
    "SSH_SCP_SEND_EOF",
    "SSH_SCP_WAIT_EOF",
```

[↑ Back to docs](libssh2_c_docs.md)

### `EWOULDBLOCK`

```
    *done = (sshc->state == SSH_STOP) ? TRUE : FALSE;
    /* if there is no error, it is not done and it did not EWOULDBLOCK, then
       try again */
```

[↑ Back to docs](libssh2_c_docs.md)

### `EXPIRE_RUN_NOW`

```
           timeout here */
        Curl_expire(data, 0, EXPIRE_RUN_NOW);

```

[↑ Back to docs](libssh2_c_docs.md)

### `Earlier`

```
/*
 * Earlier libssh2 versions did not have the ability to seek to 64-bit
 * positions with 32-bit size_t.
```

[↑ Back to docs](libssh2_c_docs.md)

### `Error`

```
  if(libssh2_init(0)) {
    DEBUGF(fprintf(stderr, "Error: libssh2_init failed\n"));
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](libssh2_c_docs.md)


## F

### `FAILURE`

```
                                                    &keylen, &sshkeytype);
    int keycheck = LIBSSH2_KNOWNHOST_CHECK_FAILURE;
    int keybit = 0;
```

[↑ Back to docs](libssh2_c_docs.md)

### `FALLTHROUGH`

```
      state(data, SSH_SESSION_FREE);
      FALLTHROUGH();
    case CURLKHSTAT_DEFER:
```

[↑ Back to docs](libssh2_c_docs.md)

### `FALSE`

```
       */
      sshc->authed = FALSE;

```

[↑ Back to docs](libssh2_c_docs.md)

### `FIRSTSOCKET`

```
  struct ssh_conn *sshc = &conn->proto.sshc;
  curl_socket_t sock = conn->sock[FIRSTSOCKET];
  int rc = LIBSSH2_ERROR_NONE;
```

[↑ Back to docs](libssh2_c_docs.md)

### `FTP`

```
  libssh2_sftp_symlink_ex((s), (p), curlx_uztoui(strlen(p)),    \
                          (t), (m), LIBSSH2_SFTP_REALPATH)

```

[↑ Back to docs](libssh2_c_docs.md)

### `Failed`

```
                 CURL_READFUNC_ABORT return code still aborts */
              failf(data, "Failed to read data");
              return CURLE_FTP_COUL...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Failure`

```
        (void)libssh2_session_last_error(sshc->ssh_session, &err_msg, NULL, 0);
        failf(data, "Failure establishing ssh session: %d, %s", rc, er...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Figure`

```
      /*
       * Figure out authentication methods
       * NB: As soon as we have provided a username to an openssh server we
```

[↑ Back to docs](libssh2_c_docs.md)

### `File`

```
      Curl_xfer_setup_nop(data);
      infof(data, "File already completely downloaded");
      state(data, SSH_STOP);
```

[↑ Back to docs](libssh2_c_docs.md)

### `Find`

```

    /* Find the position of any = padding characters in the public key */
    while((pubkey_sha256[pub_pos] != '=') && pubkey_sha256[pub_pos]) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `For`

```
    while(!libssh2_knownhost_get(sshc->kh, &store, store)) {
      /* For non-standard ports, the name will be enclosed in */
      /* square brackets...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Found`

```
      int rc;
      infof(data, "Found host %s in %s",
            conn->host.name, data->set.str[STRING_SSH_KNOWNHOSTS]);
```

[↑ Back to docs](libssh2_c_docs.md)


## G

### `GETSOCK_BLANK`

```
{
  int bitmap = GETSOCK_BLANK;
  (void)data;
```

[↑ Back to docs](libssh2_c_docs.md)

### `GETSOCK_READSOCK`

```
  if(conn->waitfor & KEEP_RECV)
    bitmap |= GETSOCK_READSOCK(FIRSTSOCKET);

```

[↑ Back to docs](libssh2_c_docs.md)

### `GETSOCK_WRITESOCK`

```
  if(conn->waitfor & KEEP_SEND)
    bitmap |= GETSOCK_WRITESOCK(FIRSTSOCKET);

```

[↑ Back to docs](libssh2_c_docs.md)

### `Get`

```
      /*
       * Get the "home" directory
       */
```

[↑ Back to docs](libssh2_c_docs.md)


## H

### `HAS_STATVFS_SUPPORT`

```
/* libssh2_sftp_statvfs and friends were added in 1.2.6 */
#define HAS_STATVFS_SUPPORT 1
#endif
```

[↑ Back to docs](libssh2_c_docs.md)

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](libssh2_c_docs.md)

### `HAVE_FCNTL_H`

```

#ifdef HAVE_FCNTL_H
#include <fcntl.h>
```

[↑ Back to docs](libssh2_c_docs.md)

### `HAVE_LIBSSH2_AGENT_API`

```
    case SSH_AUTH_AGENT_INIT:
#ifdef HAVE_LIBSSH2_AGENT_API
      if((data->set.ssh_auth_types & CURLSSH_AUTH_AGENT)
```

[↑ Back to docs](libssh2_c_docs.md)

### `HAVE_LIBSSH2_EXIT`

```
{
#ifdef HAVE_LIBSSH2_EXIT
  (void)libssh2_exit();
```

[↑ Back to docs](libssh2_c_docs.md)

### `HAVE_LIBSSH2_INIT`

```
{
#ifdef HAVE_LIBSSH2_INIT
  if(libssh2_init(0)) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `HAVE_LIBSSH2_KNOWNHOST_API`

```

#ifdef HAVE_LIBSSH2_KNOWNHOST_API
static int sshkeycallback(struct Curl_easy *easy,
```

[↑ Back to docs](libssh2_c_docs.md)

### `HAVE_LIBSSH2_KNOWNHOST_CHECKP`

```
      else {
#ifdef HAVE_LIBSSH2_KNOWNHOST_CHECKP
        keycheck = libssh2_knownhost_checkp(sshc->kh,
```

[↑ Back to docs](libssh2_c_docs.md)

### `HAVE_LIBSSH2_SCP_SEND64`

```
 */
#ifndef HAVE_LIBSSH2_SCP_SEND64
#define SCP_SEND(a,b,c,d) libssh2_scp_send_ex(a, b, (int)(c), (size_t)d, 0, 0)
```

[↑ Back to docs](libssh2_c_docs.md)

### `HAVE_LIBSSH2_SESSION_HANDSHAKE`

```
 */
#ifdef HAVE_LIBSSH2_SESSION_HANDSHAKE
#define session_startup(x,y) libssh2_session_handshake(x, y)
```

[↑ Back to docs](libssh2_c_docs.md)

### `HAVE_LIBSSH2_SFTP_SEEK64`

```
 */
#ifdef HAVE_LIBSSH2_SFTP_SEEK64
#define SFTP_SEEK(x,y) libssh2_sftp_seek64(x, (libssh2_uint64_t)y)
```

[↑ Back to docs](libssh2_c_docs.md)

### `HAVE_LIBSSH2_VERSION`

```
      case LIBSSH2_KNOWNHOST_KEY_SSHRSA:
#ifdef HAVE_LIBSSH2_VERSION
        if(libssh2_version(0x010900))
```

[↑ Back to docs](libssh2_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](libssh2_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](libssh2_c_docs.md)

### `HOME`

```
          /* To ponder about: should really the lib be messing about with the
             HOME environment variable etc? */
          char *home = cu...
```

[↑ Back to docs](libssh2_c_docs.md)

### `HTTP`

```
#include "escape.h"
#include "http.h" /* for HTTP proxy tunnel stuff */
#include "ssh.h"
```

[↑ Back to docs](libssh2_c_docs.md)

### `HTTPS`

```
#ifndef CURL_DISABLE_PROXY
  if(conn->http_proxy.proxytype == CURLPROXY_HTTPS) {
    /*
```

[↑ Back to docs](libssh2_c_docs.md)

### `How`

```
       * Before we authenticate we should check the hostkey's fingerprint
       * against our known hosts. How that is handled (reading from file,
  ...
```

[↑ Back to docs](libssh2_c_docs.md)


## I

### `I64u`

```
        #ifdef _MSC_VER
        #define CURL_LIBSSH2_VFS_SIZE_MASK "I64u"
        #else
```

[↑ Back to docs](libssh2_c_docs.md)

### `IDN`

```
       * A subject to figure out is what hostname we need to pass in here.
       * What hostname does OpenSSH store in its file if an IDN name is
   ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `ISBLANK`

```
            return CURLE_RANGE_ERROR;
          while(*ptr && (ISBLANK(*ptr) || (*ptr == '-')))
            ptr++;
```

[↑ Back to docs](libssh2_c_docs.md)

### `ISDIGIT`

```
        sshp->quote_attrs.flags = LIBSSH2_SFTP_ATTR_UIDGID;
        if(sshp->quote_attrs.gid == 0 && !ISDIGIT(sshc->quote_path1[0]) &&
           !ssh...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](libssh2_c_docs.md)

### `Initialized`

```
        sshc->authed = TRUE;
        infof(data, "Initialized SSH public key authentication");
        state(data, SSH_AUTH_DONE);
```

[↑ Back to docs](libssh2_c_docs.md)

### `Instead`

```
       * SFTP is a binary protocol, so we do not send text commands
       * to the server. Instead, we scan for commands used by
       * OpenSSH's s...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Invalid`

```
            if(!kh_name_end) {
              infof(data, "Invalid host pattern %s in %s",
                    store->name, data->set.str[STRING_SSH_KN...
```

[↑ Back to docs](libssh2_c_docs.md)


## K

### `KEEP_RECV`

```

  if(conn->waitfor & KEEP_RECV)
    bitmap |= GETSOCK_READSOCK(FIRSTSOCKET);
```

[↑ Back to docs](libssh2_c_docs.md)

### `KEEP_SEND`

```

  if(conn->waitfor & KEEP_SEND)
    bitmap |= GETSOCK_WRITESOCK(FIRSTSOCKET);
```

[↑ Back to docs](libssh2_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](libssh2_c_docs.md)


## L

### `LIBSSH2_ALLOC_FUNC`

```
static const char *sftp_libssh2_strerror(unsigned long err);
static LIBSSH2_ALLOC_FUNC(my_libssh2_malloc);
static LIBSSH2_REALLOC_FUNC(my_libssh2_real...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_CALLBACK_RECV`

```
    libssh2_session_callback_set2(sshc->ssh_session,
                                  LIBSSH2_CALLBACK_RECV,
                                  (libss...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_CALLBACK_SEND`

```
    libssh2_session_callback_set2(sshc->ssh_session,
                                  LIBSSH2_CALLBACK_SEND,
                                  (libss...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_ERROR_ALLOC`

```

    case LIBSSH2_ERROR_ALLOC:
      return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_ERROR_EAGAIN`

```

    case LIBSSH2_ERROR_EAGAIN:
      return CURLE_AGAIN;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_ERROR_HOSTKEY_INIT`

```

    case LIBSSH2_ERROR_HOSTKEY_INIT:
    case LIBSSH2_ERROR_HOSTKEY_SIGN:
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_ERROR_HOSTKEY_SIGN`

```
    case LIBSSH2_ERROR_HOSTKEY_INIT:
    case LIBSSH2_ERROR_HOSTKEY_SIGN:
    case LIBSSH2_ERROR_PUBLICKEY_UNRECOGNIZED:
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_ERROR_NONE`

```
    /* Ordered by order of appearance in libssh2.h */
    case LIBSSH2_ERROR_NONE:
      return CURLE_OK;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_ERROR_PASSWORD_EXPIRED`

```

    case LIBSSH2_ERROR_PASSWORD_EXPIRED:
      return CURLE_LOGIN_DENIED;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_ERROR_PUBLICKEY_UNRECOGNIZED`

```
    case LIBSSH2_ERROR_HOSTKEY_SIGN:
    case LIBSSH2_ERROR_PUBLICKEY_UNRECOGNIZED:
    case LIBSSH2_ERROR_PUBLICKEY_UNVERIFIED:
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_ERROR_PUBLICKEY_UNVERIFIED`

```
    case LIBSSH2_ERROR_PUBLICKEY_UNRECOGNIZED:
    case LIBSSH2_ERROR_PUBLICKEY_UNVERIFIED:
      return CURLE_PEER_FAILED_VERIFICATION;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_ERROR_SCP_PROTOCOL`

```
     * on unknown file */
    case LIBSSH2_ERROR_SCP_PROTOCOL:
      return CURLE_REMOTE_FILE_NOT_FOUND;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_ERROR_SFTP_PROTOCOL`

```

        if(LIBSSH2_ERROR_SFTP_PROTOCOL == rc)
          /* only when there was an SFTP protocol error can we extract
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_ERROR_SOCKET_NONE`

```

    case LIBSSH2_ERROR_SOCKET_NONE:
      return CURLE_COULDNT_CONNECT;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_ERROR_SOCKET_SEND`

```

    case LIBSSH2_ERROR_SOCKET_SEND:
      return CURLE_SEND_ERROR;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_ERROR_SOCKET_TIMEOUT`

```

    case LIBSSH2_ERROR_SOCKET_TIMEOUT:
    case LIBSSH2_ERROR_TIMEOUT:
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_ERROR_TIMEOUT`

```
    case LIBSSH2_ERROR_SOCKET_TIMEOUT:
    case LIBSSH2_ERROR_TIMEOUT:
      return CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FLAG_COMPRESS`

```
#if LIBSSH2_VERSION_NUM >= 0x010208
    if(libssh2_session_flag(sshc->ssh_session, LIBSSH2_FLAG_COMPRESS, 1) < 0)
#endif
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FREE_FUNC`

```
static LIBSSH2_REALLOC_FUNC(my_libssh2_realloc);
static LIBSSH2_FREE_FUNC(my_libssh2_free);
static CURLcode ssh_force_knownhost_key_type(struct Curl_e...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FXF_APPEND`

```
        /* Try to open for append, but create if nonexisting */
        flags = LIBSSH2_FXF_WRITE|LIBSSH2_FXF_CREAT|LIBSSH2_FXF_APPEND;
      else if(...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FXF_CREAT`

```
        /* Try to open for append, but create if nonexisting */
        flags = LIBSSH2_FXF_WRITE|LIBSSH2_FXF_CREAT|LIBSSH2_FXF_APPEND;
      else if(...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FXF_READ`

```
                             curlx_uztoui(strlen(sshp->path)),
                             LIBSSH2_FXF_READ, (long)data->set.new_file_perms,
        ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FXF_TRUNC`

```
        /* Clear file before writing (normal behavior) */
        flags = LIBSSH2_FXF_WRITE|LIBSSH2_FXF_CREAT|LIBSSH2_FXF_TRUNC;

```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FXF_WRITE`

```
        /* Try to open for append, but create if nonexisting */
        flags = LIBSSH2_FXF_WRITE|LIBSSH2_FXF_CREAT|LIBSSH2_FXF_APPEND;
      else if(...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_BAD_MESSAGE`

```

    case LIBSSH2_FX_BAD_MESSAGE:
      return "Bad message from SFTP server";
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_CONNECTION_LOST`

```

    case LIBSSH2_FX_CONNECTION_LOST:
      return "Connection to SFTP server lost";
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_DIR_NOT_EMPTY`

```

    case LIBSSH2_FX_DIR_NOT_EMPTY:
      return CURLE_QUOTE_ERROR;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_FAILURE`

```
        if(((sftperr == LIBSSH2_FX_NO_SUCH_FILE) ||
            (sftperr == LIBSSH2_FX_FAILURE) ||
            (sftperr == LIBSSH2_FX_NO_SUCH_PATH)) &...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_FILE_ALREADY_EXISTS`

```

    case LIBSSH2_FX_FILE_ALREADY_EXISTS:
      return CURLE_REMOTE_FILE_EXISTS;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_INVALID_FILENAME`

```

    case LIBSSH2_FX_INVALID_FILENAME:
      return "Invalid filename";
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_INVALID_HANDLE`

```

    case LIBSSH2_FX_INVALID_HANDLE:
      return "Invalid handle";
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_LINK_LOOP`

```

    case LIBSSH2_FX_LINK_LOOP:
      return "Link points to itself";
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_LOCK_CONFlICT`

```
    case LIBSSH2_FX_WRITE_PROTECT:
    case LIBSSH2_FX_LOCK_CONFlICT:
      return CURLE_REMOTE_ACCESS_DENIED;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_NOT_A_DIRECTORY`

```

    case LIBSSH2_FX_NOT_A_DIRECTORY:
      return "Not a directory";
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_NO_CONNECTION`

```

    case LIBSSH2_FX_NO_CONNECTION:
      return "Not connected to SFTP server";
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_NO_MEDIA`

```

    case LIBSSH2_FX_NO_MEDIA:
      return "No media";
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_NO_SPACE_ON_FILESYSTEM`

```

    case LIBSSH2_FX_NO_SPACE_ON_FILESYSTEM:
    case LIBSSH2_FX_QUOTA_EXCEEDED:
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_NO_SUCH_FILE`

```

    case LIBSSH2_FX_NO_SUCH_FILE:
    case LIBSSH2_FX_NO_SUCH_PATH:
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_NO_SUCH_PATH`

```
    case LIBSSH2_FX_NO_SUCH_FILE:
    case LIBSSH2_FX_NO_SUCH_PATH:
      return CURLE_REMOTE_FILE_NOT_FOUND;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_OK`

```
  switch(err) {
    case LIBSSH2_FX_OK:
      return CURLE_OK;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_OP_UNSUPPORTED`

```

    case LIBSSH2_FX_OP_UNSUPPORTED:
      return "Operation not supported by SFTP server";
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_PERMISSION_DENIED`

```

    case LIBSSH2_FX_PERMISSION_DENIED:
    case LIBSSH2_FX_WRITE_PROTECT:
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_QUOTA_EXCEEDED`

```
    case LIBSSH2_FX_NO_SPACE_ON_FILESYSTEM:
    case LIBSSH2_FX_QUOTA_EXCEEDED:
      return CURLE_REMOTE_DISK_FULL;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_UNKNOWN_PRINCIPLE`

```

    case LIBSSH2_FX_UNKNOWN_PRINCIPLE:
      return "Unknown principle";
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_FX_WRITE_PROTECT`

```
    case LIBSSH2_FX_PERMISSION_DENIED:
    case LIBSSH2_FX_WRITE_PROTECT:
    case LIBSSH2_FX_LOCK_CONFlICT:
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_HOSTKEY_HASH_MD5`

```
    fingerprint = libssh2_hostkey_hash(sshc->ssh_session,
                                       LIBSSH2_HOSTKEY_HASH_MD5);

```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_HOSTKEY_HASH_SHA256`

```

#ifdef LIBSSH2_HOSTKEY_HASH_SHA256
    /* The fingerprint points to static storage (!), do not free() it. */
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_HOSTKEY_TYPE_DSS`

```
    break;
  case LIBSSH2_HOSTKEY_TYPE_DSS:
    keytype = CURLKHTYPE_DSS;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_HOSTKEY_TYPE_ECDSA_256`

```
    break;
#ifdef LIBSSH2_HOSTKEY_TYPE_ECDSA_256
  case LIBSSH2_HOSTKEY_TYPE_ECDSA_256:
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_HOSTKEY_TYPE_ECDSA_384`

```
#endif
#ifdef LIBSSH2_HOSTKEY_TYPE_ECDSA_384
  case LIBSSH2_HOSTKEY_TYPE_ECDSA_384:
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_HOSTKEY_TYPE_ECDSA_521`

```
#endif
#ifdef LIBSSH2_HOSTKEY_TYPE_ECDSA_521
  case LIBSSH2_HOSTKEY_TYPE_ECDSA_521:
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_HOSTKEY_TYPE_ED25519`

```
#endif
#ifdef LIBSSH2_HOSTKEY_TYPE_ED25519
  case LIBSSH2_HOSTKEY_TYPE_ED25519:
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_HOSTKEY_TYPE_RSA`

```
  switch(sshkeytype) {
  case LIBSSH2_HOSTKEY_TYPE_RSA:
    keytype = CURLKHTYPE_RSA;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_KNOWNHOST_CHECK_`

```
                                                    &keylen, &sshkeytype);
    int keycheck = LIBSSH2_KNOWNHOST_CHECK_FAILURE;
    int keybit = 0;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_KNOWNHOST_CHECK_FAILURE`

```
                                                    &keylen, &sshkeytype);
    int keycheck = LIBSSH2_KNOWNHOST_CHECK_FAILURE;
    int keybit = 0;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_KNOWNHOST_CHECK_MATCH`

```
      /* proceed */
      if(keycheck != LIBSSH2_KNOWNHOST_CHECK_MATCH) {
        /* the found host+key did not match but has been told to be fine
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_KNOWNHOST_CHECK_MISMATCH`

```
        infof(data, "SSH host check: %d, key: %s", keycheck,
              (keycheck <= LIBSSH2_KNOWNHOST_CHECK_MISMATCH)?
              host->key:"<n...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_KNOWNHOST_FILE_OPENSSH`

```
                                        data->set.str[STRING_SSH_KNOWNHOSTS],
                                        LIBSSH2_KNOWNHOST_FILE_OPENSSH);...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_KNOWNHOST_KEYENC_RAW`

```
                                            LIBSSH2_KNOWNHOST_TYPE_PLAIN|
                                            LIBSSH2_KNOWNHOST_KEYENC_RAW|
  ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_KNOWNHOST_KEY_ECDSA_256`

```
      case LIBSSH2_HOSTKEY_TYPE_ECDSA_256:
        keybit = LIBSSH2_KNOWNHOST_KEY_ECDSA_256;
        break;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_KNOWNHOST_KEY_ECDSA_384`

```
      case LIBSSH2_HOSTKEY_TYPE_ECDSA_384:
        keybit = LIBSSH2_KNOWNHOST_KEY_ECDSA_384;
        break;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_KNOWNHOST_KEY_ECDSA_521`

```
      case LIBSSH2_HOSTKEY_TYPE_ECDSA_521:
        keybit = LIBSSH2_KNOWNHOST_KEY_ECDSA_521;
        break;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_KNOWNHOST_KEY_ED25519`

```
      case LIBSSH2_HOSTKEY_TYPE_ED25519:
        keybit = LIBSSH2_KNOWNHOST_KEY_ED25519;
        break;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_KNOWNHOST_KEY_MASK`

```

      switch(store->typemask & LIBSSH2_KNOWNHOST_KEY_MASK) {
#ifdef LIBSSH2_KNOWNHOST_KEY_ED25519
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_KNOWNHOST_KEY_RSA1`

```
        break;
      case LIBSSH2_KNOWNHOST_KEY_RSA1:
        failf(data, "Found host key type RSA1 which is not supported");
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_KNOWNHOST_KEY_SSHDSS`

```
      case LIBSSH2_HOSTKEY_TYPE_DSS:
        keybit = LIBSSH2_KNOWNHOST_KEY_SSHDSS;
        break;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_KNOWNHOST_KEY_SSHRSA`

```
      case LIBSSH2_HOSTKEY_TYPE_RSA:
        keybit = LIBSSH2_KNOWNHOST_KEY_SSHRSA;
        break;
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_KNOWNHOST_TYPE_PLAIN`

```
                                            remotekey, keylen,
                                            LIBSSH2_KNOWNHOST_TYPE_PLAIN|
             ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_METHOD_HOSTKEY`

```
      rc = libssh2_session_method_pref(sshc->ssh_session,
                                       LIBSSH2_METHOD_HOSTKEY, hostkey_method);
      if(rc)...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_REALLOC_FUNC`

```
static LIBSSH2_ALLOC_FUNC(my_libssh2_malloc);
static LIBSSH2_REALLOC_FUNC(my_libssh2_realloc);
static LIBSSH2_FREE_FUNC(my_libssh2_free);
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SESSION_BLOCK_INBOUND`

```
      /* translate the libssh2 define bits into our own bit defines */
      conn->waitfor = ((dir&LIBSSH2_SESSION_BLOCK_INBOUND)?KEEP_RECV:0) |
     ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SESSION_BLOCK_OUTBOUND`

```
      conn->waitfor = ((dir&LIBSSH2_SESSION_BLOCK_INBOUND)?KEEP_RECV:0) |
        ((dir&LIBSSH2_SESSION_BLOCK_OUTBOUND)?KEEP_SEND:0);
    }
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_ATTRIBUTES`

```
        }
        memset(&sshp->quote_attrs, 0, sizeof(LIBSSH2_SFTP_ATTRIBUTES));
        state(data, SSH_SFTP_QUOTE_STAT);
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_ATTR_ACMODTIME`

```

        sshp->quote_attrs.flags = LIBSSH2_SFTP_ATTR_ACMODTIME;
      }
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_ATTR_PERMISSIONS`

```
        sshp->quote_attrs.permissions = strtoul(sshc->quote_path1, NULL, 8);
        sshp->quote_attrs.flags = LIBSSH2_SFTP_ATTR_PERMISSIONS;
        ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_ATTR_SIZE`

```
      if(rc ||
         !(attrs.flags & LIBSSH2_SFTP_ATTR_SIZE) ||
         (attrs.filesize == 0)) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_ATTR_UIDGID`

```
        sshp->quote_attrs.gid = strtoul(sshc->quote_path1, NULL, 10);
        sshp->quote_attrs.flags = LIBSSH2_SFTP_ATTR_UIDGID;
        if(sshp->quo...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_OPENDIR`

```
                                                 strlen(sshp->path)),
                                               0, 0, LIBSSH2_SFTP_OPENDIR);
    ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_OPENFILE`

```
                             flags, (long)data->set.new_file_perms,
                             LIBSSH2_SFTP_OPENFILE);

```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_READLINK`

```
                                sshp->readdir_filename,
                                PATH_MAX, LIBSSH2_SFTP_READLINK);
      if(rc == LIBSSH2_ERROR...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_REALPATH`

```
  libssh2_sftp_symlink_ex((s), (p), curlx_uztoui(strlen(p)),    \
                          (t), (m), LIBSSH2_SFTP_REALPATH)

```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_RENAME_ATOMIC`

```
                                  LIBSSH2_SFTP_RENAME_OVERWRITE |
                                  LIBSSH2_SFTP_RENAME_ATOMIC |
                     ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_RENAME_NATIVE`

```
                                  LIBSSH2_SFTP_RENAME_ATOMIC |
                                  LIBSSH2_SFTP_RENAME_NATIVE);

```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_RENAME_OVERWRITE`

```
                                  curlx_uztoui(strlen(sshc->quote_path2)),
                                  LIBSSH2_SFTP_RENAME_OVERWRITE |
         ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_SETSTAT`

```
                                curlx_uztoui(strlen(sshc->quote_path2)),
                                LIBSSH2_SFTP_SETSTAT,
                       ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_STAT`

```
                                  curlx_uztoui(strlen(sshc->quote_path2)),
                                  LIBSSH2_SFTP_STAT,
                      ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_STATVFS`

```
    {
      LIBSSH2_SFTP_STATVFS statvfs;
      rc = libssh2_sftp_statvfs(sshc->sftp_session, sshc->quote_path1,
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_SYMLINK`

```
                                   curlx_uztoui(strlen(sshc->quote_path2)),
                                   LIBSSH2_SFTP_SYMLINK);
      if(rc == L...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_S_IFLNK`

```
               ((sshp->readdir_attrs.permissions & LIBSSH2_SFTP_S_IFMT) ==
                LIBSSH2_SFTP_S_IFLNK)) {
              Curl_dyn_init(&sshp-...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_SFTP_S_IFMT`

```
            if((sshp->readdir_attrs.flags & LIBSSH2_SFTP_ATTR_PERMISSIONS) &&
               ((sshp->readdir_attrs.permissions & LIBSSH2_SFTP_S_IFMT) ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_USERAUTH_KBDINT_PROMPT`

```
             int instruction_len, int num_prompts,
             const LIBSSH2_USERAUTH_KBDINT_PROMPT *prompts,
             LIBSSH2_USERAUTH_KBDINT_RE...
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_USERAUTH_KBDINT_RESPONSE`

```
             const LIBSSH2_USERAUTH_KBDINT_PROMPT *prompts,
             LIBSSH2_USERAUTH_KBDINT_RESPONSE *responses,
             void **abstract)
```

[↑ Back to docs](libssh2_c_docs.md)

### `LIBSSH2_VERSION_NUM`

```

#if LIBSSH2_VERSION_NUM >= 0x010206
/* libssh2_sftp_statvfs and friends were added in 1.2.6 */
```

[↑ Back to docs](libssh2_c_docs.md)

### `Let`

```
      if(data->state.resume_from > 0) {
        /* Let's read off the proper amount of bytes from the input. */
        if(data->set.seek_func) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](libssh2_c_docs.md)

### `Link`

```
    case LIBSSH2_FX_LINK_LOOP:
      return "Link points to itself";
  }
```

[↑ Back to docs](libssh2_c_docs.md)

### `Local`

```

/* Local functions: */
static const char *sftp_libssh2_strerror(unsigned long err);
```

[↑ Back to docs](libssh2_c_docs.md)


## M

### `MD5`

```
  struct ssh_conn *sshc = &conn->proto.sshc;
  const char *pubkey_md5 = data->set.str[STRING_SSH_HOST_PUBLIC_KEY_MD5];
  const char *pubkey_sha256 = d...
```

[↑ Back to docs](libssh2_c_docs.md)

### `MUST`

```
      /* during weird times when we have been prematurely aborted, the channel
         is still alive when we reach this state and we MUST kill the c...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Make`

```
 * function is used to figure out in what direction and stores this info so
 * that the multi interface can take advantage of it. Make sure to call th...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Map`

```
        sshc->actualcode = libssh2_session_error_to_CURLE(ssh_err);
        /* Map generic errors to upload failed */
        if(sshc->actualcode == C...
```

[↑ Back to docs](libssh2_c_docs.md)


## N

### `NOT`

```
    case LIBSSH2_FX_NO_SUCH_PATH:
      return CURLE_REMOTE_FILE_NOT_FOUND;

```

[↑ Back to docs](libssh2_c_docs.md)

### `NOTE`

```
      /*
       * NOTE!!!  libssh2 requires that the destination path is a full path
       *          that includes the destination file and name OR ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `NULL`

```
  scp_done,                             /* done */
  ZERO_NULL,                            /* do_more */
  ssh_connect,                          /* co...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Not`

```
          if(!out_of_memory && !sshc->rsa) {
            /* Nothing found; try the current dir. */
            sshc->rsa = strdup("id_rsa");
```

[↑ Back to docs](libssh2_c_docs.md)

### `Nothing`

```
          if(!out_of_memory && !sshc->rsa) {
            /* Nothing found; try the current dir. */
            sshc->rsa = strdup("id_rsa");
```

[↑ Back to docs](libssh2_c_docs.md)

### `Now`

```

      /* Now set the new attributes... */
      if(strncasecompare(cmd, "chgrp", 5)) {
```

[↑ Back to docs](libssh2_c_docs.md)


## O

### `ONLY`

```
 */
/* This is the ONLY way to change SSH state! */
static void state(struct Curl_easy *data, sshstate nowstate)
```

[↑ Back to docs](libssh2_c_docs.md)

### `Offset`

```
          if(from > size) {
            failf(data, "Offset (%"
                  CURL_FORMAT_CURL_OFF_T ") was beyond file size (%"
```

[↑ Back to docs](libssh2_c_docs.md)

### `OpenSSH`

```
       * A subject to figure out is what hostname we need to pass in here.
       * What hostname does OpenSSH store in its file if an IDN name is
   ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Operation`

```
      if(left < 0) {
        failf(data, "Operation timed out");
        return CURLE_OPERATION_TIMEDOUT;
```

[↑ Back to docs](libssh2_c_docs.md)

### `Ordered`

```
  switch(err) {
    /* Ordered by order of appearance in libssh2.h */
    case LIBSSH2_ERROR_NONE:
```

[↑ Back to docs](libssh2_c_docs.md)

### `Out`

```
                Curl_safefree(sshc->rsa);
                /* Out of guesses. Set to the empty string to avoid
                 * surprising info messa...
```

[↑ Back to docs](libssh2_c_docs.md)


## P

### `PATH_MAX`

```
    {
      char tempHome[PATH_MAX];

```

[↑ Back to docs](libssh2_c_docs.md)

### `PERFORM`

```
/* called by the multi interface to figure out what socket(s) to wait for and
   for what actions in the DO_DONE, PERFORM and WAITPERFORM states */
st...
```

[↑ Back to docs](libssh2_c_docs.md)

### `PORT_SSH`

```
  ssh_attach,                           /* attach */
  PORT_SSH,                             /* defport */
  CURLPROTO_SCP,                        /* ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `POSTQUOTE`

```
    "SSH_SFTP_QUOTE_INIT",
    "SSH_SFTP_POSTQUOTE_INIT",
    "SSH_SFTP_QUOTE",
```

[↑ Back to docs](libssh2_c_docs.md)

### `POSTQUOTE_INIT`

```
    "SSH_SFTP_QUOTE_INIT",
    "SSH_SFTP_POSTQUOTE_INIT",
    "SSH_SFTP_QUOTE",
```

[↑ Back to docs](libssh2_c_docs.md)

### `PREV`

```
      DEBUGF(infof(data, "SCP DONE phase complete"));
#if 0 /* PREV */
      state(data, SSH_SESSION_DISCONNECT);
```

[↑ Back to docs](libssh2_c_docs.md)

### `PROTOPT_CLOSEACTION`

```
  CURLPROTO_SCP,                        /* family */
  PROTOPT_DIRLOCK | PROTOPT_CLOSEACTION
  | PROTOPT_NOURLQUERY                  /* flags */
```

[↑ Back to docs](libssh2_c_docs.md)

### `PROTOPT_DIRLOCK`

```
  CURLPROTO_SCP,                        /* family */
  PROTOPT_DIRLOCK | PROTOPT_CLOSEACTION
  | PROTOPT_NOURLQUERY                  /* flags */
```

[↑ Back to docs](libssh2_c_docs.md)

### `PROTOPT_NOURLQUERY`

```
  PROTOPT_DIRLOCK | PROTOPT_CLOSEACTION
  | PROTOPT_NOURLQUERY                  /* flags */
};
```

[↑ Back to docs](libssh2_c_docs.md)

### `PROTO_FAMILY_SSH`

```
  DEBUGASSERT(conn);
  if(conn->handler->protocol & PROTO_FAMILY_SSH) {
    struct ssh_conn *sshc = &conn->proto.sshc;
```

[↑ Back to docs](libssh2_c_docs.md)

### `PWD`

```
        }
        Curl_debug(data, CURLINFO_HEADER_OUT, (char *)"PWD\n", 4);
        Curl_debug(data, CURLINFO_HEADER_IN, tmp, strlen(tmp));
```

[↑ Back to docs](libssh2_c_docs.md)

### `Password`

```
  if(conn->passwd) {
    infof(data, "Password: %s", conn->passwd);
  }
```

[↑ Back to docs](libssh2_c_docs.md)

### `Permission`

```
    case LIBSSH2_FX_PERMISSION_DENIED:
      return "Permission denied";

```

[↑ Back to docs](libssh2_c_docs.md)

### `Post`

```
  if(!status) {
    /* Post quote commands are executed after the SFTP_CLOSE state to avoid
       errors that could happen due to open file handles d...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](libssh2_c_docs.md)


## Q

### `QUIT`

```
    "SSH_SESSION_FREE",
    "QUIT"
  };
```

[↑ Back to docs](libssh2_c_docs.md)


## R

### `RSA1`

```
        break;
      case LIBSSH2_KNOWNHOST_KEY_RSA1:
        failf(data, "Found host key type RSA1 which is not supported");
```

[↑ Back to docs](libssh2_c_docs.md)

### `Reason`

```
        char *err_msg = NULL;
        char unknown[] = "Reason unknown (-1)";
        if(rc == -1) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `Remote`

```
            "Denied establishing ssh session: mismatch sha256 fingerprint. "
            "Remote %s is not equal to %s", fingerprint_b64, pubkey_sha25...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Return`

```
      else {
        /* Return the error type */
        sftperr = libssh2_sftp_last_error(sshc->sftp_session);
```

[↑ Back to docs](libssh2_c_docs.md)


## S

### `SCP`

```
/*
 * SCP protocol handler.
 */
```

[↑ Back to docs](libssh2_c_docs.md)

### `SCP_SEND`

```
    "SSH_SCP_DONE",
    "SSH_SCP_SEND_EOF",
    "SSH_SCP_WAIT_EOF",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SEEK_SET`

```
          seekerr = data->set.seek_func(data->set.seek_client,
                                        data->state.resume_from, SEEK_SET);
          C...
```

[↑ Back to docs](libssh2_c_docs.md)

### `SFTP`

```
  libssh2_sftp_symlink_ex((s), (p), curlx_uztoui(strlen(p)),    \
                          (t), (m), LIBSSH2_SFTP_REALPATH)

```

[↑ Back to docs](libssh2_c_docs.md)

### `SFTP_CLOSE`

```
    "SSH_SFTP_DOWNLOAD_STAT",
    "SSH_SFTP_CLOSE",
    "SSH_SFTP_SHUTDOWN",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SFTP_SEEK`

```
 */
#ifdef HAVE_LIBSSH2_SFTP_SEEK64
#define SFTP_SEEK(x,y) libssh2_sftp_seek64(x, (libssh2_uint64_t)y)
```

[↑ Back to docs](libssh2_c_docs.md)

### `SHA256`

```
  const char *pubkey_md5 = data->set.str[STRING_SSH_HOST_PUBLIC_KEY_MD5];
  const char *pubkey_sha256 = data->set.str[STRING_SSH_HOST_PUBLIC_KEY_SHA25...
```

[↑ Back to docs](libssh2_c_docs.md)

### `SIZEOF_LONG`

```
        }
#if SIZEOF_TIME_T > SIZEOF_LONG
        if(date > 0xffffffff) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `SIZEOF_TIME_T`

```
        }
#if SIZEOF_TIME_T > SIZEOF_LONG
        if(date > 0xffffffff) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH`

```

/* #define CURL_LIBSSH2_DEBUG */

```

[↑ Back to docs](libssh2_c_docs.md)

### `SSHPROTO`

```
  struct connectdata *conn = data->conn;
  struct SSHPROTO *sshp = data->req.p.ssh;
  struct ssh_conn *sshc = &conn->proto.sshc;
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_AUTHLIST`

```
    "SSH_HOSTKEY",
    "SSH_AUTHLIST",
    "SSH_AUTH_PKEY_INIT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_AUTH_AGENT`

```
    "SSH_AUTH_PASS",
    "SSH_AUTH_AGENT_INIT",
    "SSH_AUTH_AGENT_LIST",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_AUTH_AGENT_INIT`

```
    "SSH_AUTH_PASS",
    "SSH_AUTH_AGENT_INIT",
    "SSH_AUTH_AGENT_LIST",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_AUTH_AGENT_LIST`

```
    "SSH_AUTH_AGENT_INIT",
    "SSH_AUTH_AGENT_LIST",
    "SSH_AUTH_AGENT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_AUTH_DONE`

```
    "SSH_AUTH_GSSAPI",
    "SSH_AUTH_DONE",
    "SSH_SFTP_INIT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_AUTH_GSSAPI`

```
    "SSH_AUTH_KEY",
    "SSH_AUTH_GSSAPI",
    "SSH_AUTH_DONE",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_AUTH_HOST`

```
    "SSH_AUTH_AGENT",
    "SSH_AUTH_HOST_INIT",
    "SSH_AUTH_HOST",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_AUTH_HOST_INIT`

```
    "SSH_AUTH_AGENT",
    "SSH_AUTH_HOST_INIT",
    "SSH_AUTH_HOST",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_AUTH_KEY`

```
    "SSH_AUTH_HOST",
    "SSH_AUTH_KEY_INIT",
    "SSH_AUTH_KEY",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_AUTH_KEY_INIT`

```
    "SSH_AUTH_HOST",
    "SSH_AUTH_KEY_INIT",
    "SSH_AUTH_KEY",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_AUTH_PASS`

```
    "SSH_AUTH_PKEY",
    "SSH_AUTH_PASS_INIT",
    "SSH_AUTH_PASS",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_AUTH_PASS_INIT`

```
    "SSH_AUTH_PKEY",
    "SSH_AUTH_PASS_INIT",
    "SSH_AUTH_PASS",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_AUTH_PKEY`

```
    "SSH_AUTHLIST",
    "SSH_AUTH_PKEY_INIT",
    "SSH_AUTH_PKEY",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_AUTH_PKEY_INIT`

```
    "SSH_AUTHLIST",
    "SSH_AUTH_PKEY_INIT",
    "SSH_AUTH_PKEY",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_HOSTKEY`

```
    "SSH_S_STARTUP",
    "SSH_HOSTKEY",
    "SSH_AUTHLIST",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_INIT`

```
    "SSH_STOP",
    "SSH_INIT",
    "SSH_S_STARTUP",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_LAST`

```
  /* a precaution to make sure the lists are in sync */
  DEBUGASSERT(sizeof(names)/sizeof(names[0]) == SSH_LAST);

```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_NO_STATE`

```
      sshc->secondCreateDirs = 0;
      sshc->nextstate = SSH_NO_STATE;
      sshc->actualcode = CURLE_OK;
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_QUIT`

```

    case SSH_QUIT:
    default:
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SCP_CHANNEL_FREE`

```
    "SSH_SCP_WAIT_CLOSE",
    "SSH_SCP_CHANNEL_FREE",
    "SSH_SESSION_DISCONNECT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SCP_DONE`

```
    "SSH_SCP_DOWNLOAD",
    "SSH_SCP_DONE",
    "SSH_SCP_SEND_EOF",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SCP_DOWNLOAD`

```
    "SSH_SCP_UPLOAD_INIT",
    "SSH_SCP_DOWNLOAD_INIT",
    "SSH_SCP_DOWNLOAD",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SCP_DOWNLOAD_INIT`

```
    "SSH_SCP_UPLOAD_INIT",
    "SSH_SCP_DOWNLOAD_INIT",
    "SSH_SCP_DOWNLOAD",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SCP_SEND_EOF`

```
    "SSH_SCP_DONE",
    "SSH_SCP_SEND_EOF",
    "SSH_SCP_WAIT_EOF",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SCP_TRANS_INIT`

```
    "SSH_SFTP_SHUTDOWN",
    "SSH_SCP_TRANS_INIT",
    "SSH_SCP_UPLOAD_INIT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SCP_UPLOAD_INIT`

```
    "SSH_SCP_TRANS_INIT",
    "SSH_SCP_UPLOAD_INIT",
    "SSH_SCP_DOWNLOAD_INIT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SCP_WAIT_CLOSE`

```
    "SSH_SCP_WAIT_EOF",
    "SSH_SCP_WAIT_CLOSE",
    "SSH_SCP_CHANNEL_FREE",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SCP_WAIT_EOF`

```
    "SSH_SCP_SEND_EOF",
    "SSH_SCP_WAIT_EOF",
    "SSH_SCP_WAIT_CLOSE",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SESSION_DISCONNECT`

```
    "SSH_SCP_CHANNEL_FREE",
    "SSH_SESSION_DISCONNECT",
    "SSH_SESSION_FREE",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SESSION_FREE`

```
    "SSH_SESSION_DISCONNECT",
    "SSH_SESSION_FREE",
    "QUIT"
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_CLOSE`

```
    "SSH_SFTP_DOWNLOAD_STAT",
    "SSH_SFTP_CLOSE",
    "SSH_SFTP_SHUTDOWN",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_CREATE_DIRS`

```
    "SSH_SFTP_UPLOAD_INIT",
    "SSH_SFTP_CREATE_DIRS_INIT",
    "SSH_SFTP_CREATE_DIRS",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_CREATE_DIRS_INIT`

```
    "SSH_SFTP_UPLOAD_INIT",
    "SSH_SFTP_CREATE_DIRS_INIT",
    "SSH_SFTP_CREATE_DIRS",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_CREATE_DIRS_MKDIR`

```
    "SSH_SFTP_CREATE_DIRS",
    "SSH_SFTP_CREATE_DIRS_MKDIR",
    "SSH_SFTP_READDIR_INIT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_DOWNLOAD_INIT`

```
    "SSH_SFTP_READDIR_DONE",
    "SSH_SFTP_DOWNLOAD_INIT",
    "SSH_SFTP_DOWNLOAD_STAT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_DOWNLOAD_STAT`

```
    "SSH_SFTP_DOWNLOAD_INIT",
    "SSH_SFTP_DOWNLOAD_STAT",
    "SSH_SFTP_CLOSE",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_FILETIME`

```
    "SSH_SFTP_GETINFO",
    "SSH_SFTP_FILETIME",
    "SSH_SFTP_TRANS_INIT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_GETINFO`

```
    "SSH_SFTP_QUOTE_STATVFS",
    "SSH_SFTP_GETINFO",
    "SSH_SFTP_FILETIME",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_INIT`

```
    "SSH_AUTH_DONE",
    "SSH_SFTP_INIT",
    "SSH_SFTP_REALPATH",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_NEXT_QUOTE`

```
    "SSH_SFTP_QUOTE",
    "SSH_SFTP_NEXT_QUOTE",
    "SSH_SFTP_QUOTE_STAT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_POSTQUOTE_INIT`

```
    "SSH_SFTP_QUOTE_INIT",
    "SSH_SFTP_POSTQUOTE_INIT",
    "SSH_SFTP_QUOTE",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_QUOTE`

```
    "SSH_SFTP_REALPATH",
    "SSH_SFTP_QUOTE_INIT",
    "SSH_SFTP_POSTQUOTE_INIT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_QUOTE_INIT`

```
    "SSH_SFTP_REALPATH",
    "SSH_SFTP_QUOTE_INIT",
    "SSH_SFTP_POSTQUOTE_INIT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_QUOTE_MKDIR`

```
    "SSH_SFTP_QUOTE_SYMLINK",
    "SSH_SFTP_QUOTE_MKDIR",
    "SSH_SFTP_QUOTE_RENAME",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_QUOTE_RENAME`

```
    "SSH_SFTP_QUOTE_MKDIR",
    "SSH_SFTP_QUOTE_RENAME",
    "SSH_SFTP_QUOTE_RMDIR",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_QUOTE_RMDIR`

```
    "SSH_SFTP_QUOTE_RENAME",
    "SSH_SFTP_QUOTE_RMDIR",
    "SSH_SFTP_QUOTE_UNLINK",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_QUOTE_SETSTAT`

```
    "SSH_SFTP_QUOTE_STAT",
    "SSH_SFTP_QUOTE_SETSTAT",
    "SSH_SFTP_QUOTE_SYMLINK",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_QUOTE_STAT`

```
    "SSH_SFTP_NEXT_QUOTE",
    "SSH_SFTP_QUOTE_STAT",
    "SSH_SFTP_QUOTE_SETSTAT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_QUOTE_STATVFS`

```
    "SSH_SFTP_QUOTE_UNLINK",
    "SSH_SFTP_QUOTE_STATVFS",
    "SSH_SFTP_GETINFO",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_QUOTE_SYMLINK`

```
    "SSH_SFTP_QUOTE_SETSTAT",
    "SSH_SFTP_QUOTE_SYMLINK",
    "SSH_SFTP_QUOTE_MKDIR",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_QUOTE_UNLINK`

```
    "SSH_SFTP_QUOTE_RMDIR",
    "SSH_SFTP_QUOTE_UNLINK",
    "SSH_SFTP_QUOTE_STATVFS",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_READDIR`

```
    "SSH_SFTP_CREATE_DIRS_MKDIR",
    "SSH_SFTP_READDIR_INIT",
    "SSH_SFTP_READDIR",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_READDIR_BOTTOM`

```
    "SSH_SFTP_READDIR_LINK",
    "SSH_SFTP_READDIR_BOTTOM",
    "SSH_SFTP_READDIR_DONE",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_READDIR_DONE`

```
    "SSH_SFTP_READDIR_BOTTOM",
    "SSH_SFTP_READDIR_DONE",
    "SSH_SFTP_DOWNLOAD_INIT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_READDIR_INIT`

```
    "SSH_SFTP_CREATE_DIRS_MKDIR",
    "SSH_SFTP_READDIR_INIT",
    "SSH_SFTP_READDIR",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_READDIR_LINK`

```
    "SSH_SFTP_READDIR",
    "SSH_SFTP_READDIR_LINK",
    "SSH_SFTP_READDIR_BOTTOM",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_REALPATH`

```
    "SSH_SFTP_INIT",
    "SSH_SFTP_REALPATH",
    "SSH_SFTP_QUOTE_INIT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_SHUTDOWN`

```
    "SSH_SFTP_CLOSE",
    "SSH_SFTP_SHUTDOWN",
    "SSH_SCP_TRANS_INIT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_TRANS_INIT`

```
    "SSH_SFTP_FILETIME",
    "SSH_SFTP_TRANS_INIT",
    "SSH_SFTP_UPLOAD_INIT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_SFTP_UPLOAD_INIT`

```
    "SSH_SFTP_TRANS_INIT",
    "SSH_SFTP_UPLOAD_INIT",
    "SSH_SFTP_CREATE_DIRS_INIT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_STOP`

```
  static const char * const names[] = {
    "SSH_STOP",
    "SSH_INIT",
```

[↑ Back to docs](libssh2_c_docs.md)

### `SSH_S_STARTUP`

```
    "SSH_INIT",
    "SSH_S_STARTUP",
    "SSH_HOSTKEY",
```

[↑ Back to docs](libssh2_c_docs.md)

### `STRING_SSH_HOST_PUBLIC_KEY_MD5`

```
  struct ssh_conn *sshc = &conn->proto.sshc;
  const char *pubkey_md5 = data->set.str[STRING_SSH_HOST_PUBLIC_KEY_MD5];
  const char *pubkey_sha256 = d...
```

[↑ Back to docs](libssh2_c_docs.md)

### `STRING_SSH_HOST_PUBLIC_KEY_SHA256`

```
  const char *pubkey_md5 = data->set.str[STRING_SSH_HOST_PUBLIC_KEY_MD5];
  const char *pubkey_sha256 = data->set.str[STRING_SSH_HOST_PUBLIC_KEY_SHA25...
```

[↑ Back to docs](libssh2_c_docs.md)

### `STRING_SSH_KNOWNHOSTS`

```
#ifdef HAVE_LIBSSH2_KNOWNHOST_API
  if(data->set.str[STRING_SSH_KNOWNHOSTS]) {
    /* we are asked to verify the host against a file */
```

[↑ Back to docs](libssh2_c_docs.md)

### `STRING_SSH_PRIVATE_KEY`

```

        if(data->set.str[STRING_SSH_PRIVATE_KEY])
          sshc->rsa = strdup(data->set.str[STRING_SSH_PRIVATE_KEY]);
```

[↑ Back to docs](libssh2_c_docs.md)

### `STRING_SSH_PUBLIC_KEY`

```
         */
        if(data->set.str[STRING_SSH_PUBLIC_KEY]
           /* treat empty string the same way as NULL */
```

[↑ Back to docs](libssh2_c_docs.md)

### `See`

```
    /* The length of fingerprint is 32 bytes for SHA256.
     * See libssh2_hostkey_hash documentation. */
    if(Curl_base64_encode(fingerprint, 32, ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Send`

```
      if(data->set.quote) {
        infof(data, "Sending quote commands");
        sshc->quote_item = data->set.quote;
```

[↑ Back to docs](libssh2_c_docs.md)

### `Sending`

```
      if(data->set.quote) {
        infof(data, "Sending quote commands");
        sshc->quote_item = data->set.quote;
```

[↑ Back to docs](libssh2_c_docs.md)

### `Set`

```

      infof(data, "Set \"%s\" as SSH hostkey type", hostkey_method);
      rc = libssh2_session_method_pref(sshc->ssh_session,
```

[↑ Back to docs](libssh2_c_docs.md)

### `Setup`

```

    /* Setup the actual download */
    if(data->req.size == 0) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `Shutdown`

```
      if(sshc->ssh_session) {
        rc = libssh2_session_disconnect(sshc->ssh_session, "Shutdown");
        if(rc == LIBSSH2_ERROR_EAGAIN) {
```

[↑ Back to docs](libssh2_c_docs.md)

### `Since`

```
      if(!strncasecompare(cmd, "chmod", 5)) {
        /* Since chown and chgrp only set owner OR group but libssh2 wants to
         * set them both a...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Sometimes`

```
        if(!sshc->actualcode) {
          /* Sometimes, for some reason libssh2_sftp_last_error() returns zero
             even though libssh2_sftp_o...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Start`

```
      /*
       * Start the libssh2 sftp session
       */
```

[↑ Back to docs](libssh2_c_docs.md)

### `State`

```
/*
 * SSH State machine related code
 */
```

[↑ Back to docs](libssh2_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](libssh2_c_docs.md)

### `Store`

```

    /* Store the underlying TLS recv/send function pointers to be used when
       reading from the proxy */
```

[↑ Back to docs](libssh2_c_docs.md)

### `Support`

```
      /*
       * Support some of the "FTP" commands
       *
```

[↑ Back to docs](libssh2_c_docs.md)

### `Syntax`

```
      if(!cp) {
        failf(data, "Syntax error command '%s', missing parameter",
              cmd);
```

[↑ Back to docs](libssh2_c_docs.md)


## T

### `TIMER_APPCONNECT`

```

      Curl_pgrsTime(data, TIMER_APPCONNECT); /* SSH is connected */

```

[↑ Back to docs](libssh2_c_docs.md)

### `TLS`

```

  /* swap in the TLS reader function for this call only, and then swap back
     the SSH one again */
```

[↑ Back to docs](libssh2_c_docs.md)

### `TRUE`

```
 * blocking and without reaching the end. The data the pointer 'block' points
 * to will be set to TRUE if the libssh2 function returns LIBSSH2_ERROR_...
```

[↑ Back to docs](libssh2_c_docs.md)

### `That`

```
       * possible to get a 'generic' list (not user-specific) of authentication
       * methods, presumably with a blank username. That will not work...
```

[↑ Back to docs](libssh2_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](libssh2_c_docs.md)

### `There`

```
/*
 * The DO function is generic for both protocols. There was previously two
 * separate ones but this way means less duplicated code.
```

[↑ Back to docs](libssh2_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](libssh2_c_docs.md)

### `Thus`

```
       * NB: As soon as we have provided a username to an openssh server we
       * must never change it later. Thus, always specify the correct user...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Try`

```
          if(home) {
            /* Try ~/.ssh first. */
            sshc->rsa = aprintf("%s/.ssh/id_rsa", home);
```

[↑ Back to docs](libssh2_c_docs.md)


## U

### `USE_LIBSSH2`

```

#ifdef USE_LIBSSH2

```

[↑ Back to docs](libssh2_c_docs.md)

### `Unknown`

```
      default:
        failf(data, "Unknown host key type: %i",
              (store->typemask & LIBSSH2_KNOWNHOST_KEY_MASK));
```

[↑ Back to docs](libssh2_c_docs.md)

### `Unless`

```
        /*
         * Unless the user explicitly specifies a public key file, let
         * libssh2 extract the public key from the private key file.
```

[↑ Back to docs](libssh2_c_docs.md)

### `Upload`

```
        }
        failf(data, "Upload failed: %s (%lu/%d)",
              sftperr != LIBSSH2_FX_OK ?
```

[↑ Back to docs](libssh2_c_docs.md)

### `User`

```
  if(conn->user) {
    infof(data, "User: %s", conn->user);
  }
```

[↑ Back to docs](libssh2_c_docs.md)

### `Uses`

```
#if LIBSSH2_VERSION_NUM >= 0x010b01
    infof(data, "Uses HTTPS proxy");
    libssh2_session_callback_set2(sshc->ssh_session,
```

[↑ Back to docs](libssh2_c_docs.md)

### `Using`

```
        if(sshc->rsa_pub)
          infof(data, "Using SSH public key file '%s'", sshc->rsa_pub);
        infof(data, "Using SSH private key file '%s'...
```

[↑ Back to docs](libssh2_c_docs.md)


## W

### `WAITPERFORM`

```
/* called by the multi interface to figure out what socket(s) to wait for and
   for what actions in the DO_DONE, PERFORM and WAITPERFORM states */
st...
```

[↑ Back to docs](libssh2_c_docs.md)

### `WARNING`

```
        if(addrc)
          infof(data, "WARNING: adding the known host %s failed",
                conn->host.name);
```

[↑ Back to docs](libssh2_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](libssh2_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](libssh2_c_docs.md)

### `What`

```
       * A subject to figure out is what hostname we need to pass in here.
       * What hostname does OpenSSH store in its file if an IDN name is
   ...
```

[↑ Back to docs](libssh2_c_docs.md)

### `When`

```
/*
 * When one of the libssh2 functions has returned LIBSSH2_ERROR_EAGAIN this
 * function is used to figure out in what direction and stores this inf...
```

[↑ Back to docs](libssh2_c_docs.md)

### `Work`

```
      /*
       * Work on getting the specified file
       */
```

[↑ Back to docs](libssh2_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](libssh2_c_docs.md)


## Z

### `ZERO_NULL`

```
  scp_done,                             /* done */
  ZERO_NULL,                            /* do_more */
  ssh_connect,                          /* co...
```

[↑ Back to docs](libssh2_c_docs.md)


## _

### `_does`

```
 * that the multi interface can take advantage of it. Make sure to call this
 * function in all cases so that when it _does not_ return EAGAIN we can
...
```

[↑ Back to docs](libssh2_c_docs.md)

### `_receiving_`

```

    /* we want to use the _receiving_ function even when the socket turns
       out writableable as the underlying libssh2 recv function will deal
```

[↑ Back to docs](libssh2_c_docs.md)

### `_sending_`

```

        /* we want to use the _sending_ function even when the socket turns
           out readable as the underlying libssh2 sftp send function will...
```

[↑ Back to docs](libssh2_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
