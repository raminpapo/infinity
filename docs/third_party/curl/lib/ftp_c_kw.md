# Keywords Index: ftp.c

**Source:** `third_party/curl/lib/ftp.c`
**Total Keywords:** 500

---


## A

### `ABOR`

```
      close_secondarysocket(data);
      return CURLE_ABORTED_BY_CALLBACK;
    }
```

[↑ Back to docs](ftp_c_docs.md)

### `ACCT`

```
  "PASS",
  "ACCT",
  "PBSZ",
```

[↑ Back to docs](ftp_c_docs.md)

### `AF_INET`

```
#ifdef USE_IPV6
          if(Curl_inet_pton(AF_INET6, string_ftpport, &sa6->sin6_addr) == 1) {
            /* ipv6 */
```

[↑ Back to docs](ftp_c_docs.md)

### `AF_INET6`

```
#ifdef USE_IPV6
          if(Curl_inet_pton(AF_INET6, string_ftpport, &sa6->sin6_addr) == 1) {
            /* ipv6 */
```

[↑ Back to docs](ftp_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ftp_c_docs.md)

### `API`

```

/* Local API functions */
#ifndef DEBUGBUILD
```

[↑ Back to docs](ftp_c_docs.md)

### `APPE`

```
       do not another ftp command. We just skip the source file
       offset and then we APPEND the rest on the file instead */

```

[↑ Back to docs](ftp_c_docs.md)

### `APPEND`

```
       do not another ftp command. We just skip the source file
       offset and then we APPEND the rest on the file instead */

```

[↑ Back to docs](ftp_c_docs.md)

### `ASCII`

```
 * Lineend Conversions
 * On ASCII transfers, e.g. directory listings, we might get lines
 * ending in '\r\n' and we prefer just '\n'.
```

[↑ Back to docs](ftp_c_docs.md)

### `AUTH`

```
  "WAIT220",
  "AUTH",
  "USER",
```

[↑ Back to docs](ftp_c_docs.md)

### `Accept`

```
 *
 * AcceptServerConnect()
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `AcceptServerConnect`

```
 *
 * AcceptServerConnect()
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `Access`

```
    else {
      failf(data, "Access denied: %03d", ftpcode);
      result = CURLE_LOGIN_DENIED;
```

[↑ Back to docs](ftp_c_docs.md)

### `Add`

```
  else {
    /* Add timeout to multi handle and break out of the loop */
    Curl_expire(data, data->set.accepttimeout ?
```

[↑ Back to docs](ftp_c_docs.md)

### `After`

```
 *
 * After connection request is received from the server this function is
 * called to accept the connection and close the listening socket
```

[↑ Back to docs](ftp_c_docs.md)

### `Alas`

```
   *
   * Alas, read as much as possible, split up into lines, use the ending
   * line in a response or continue reading.  */
```

[↑ Back to docs](ftp_c_docs.md)

### `All`

```
 *
 * AllowServerConnect()
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `AllowServerConnect`

```
 *
 * AllowServerConnect()
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `Always`

```
    }
    /* Always pass on the EOS type indicator */
    return Curl_cwriter_write(data, writer->next, type, buf, 0);
```

[↑ Back to docs](ftp_c_docs.md)

### `Any`

```

  /* Any remaining data does not contain a '\r' */
  if(blen) {
```

[↑ Back to docs](ftp_c_docs.md)

### `Authentication`

```
        }
        infof(data, "Authentication successful");
      }
```

[↑ Back to docs](ftp_c_docs.md)


## B

### `BINARY`

```
      A;
      150 Opening BINARY mode data connection for /etc/passwd (2241
      bytes).  (ok, the file is being transferred)
```

[↑ Back to docs](ftp_c_docs.md)

### `BLOCKING`

```
/*
 * Curl_GetFTPResponse() is a BLOCKING function to read the full response
 * from a server after a command.
```

[↑ Back to docs](ftp_c_docs.md)

### `BODY`

```
/*
 * NOTE: back in the old days, we added code in the FTP code that made NOBODY
 * requests on files respond with headers passed to the client/stdout...
```

[↑ Back to docs](ftp_c_docs.md)

### `BUFFER`

```
  if(conn->bits.ftp_use_control_ssl) {
    /* PBSZ = PROTECTION BUFFER SIZE.

```

[↑ Back to docs](ftp_c_docs.md)

### `Bad`

```
  else {
    failf(data, "Bad PASV/EPSV response: %03d", ftpcode);
    return CURLE_FTP_WEIRD_PASV_REPLY;
```

[↑ Back to docs](ftp_c_docs.md)

### `But`

```
     * make sure we do not just wait for input while there is unhandled data in
     * that cache. But also, if the cache is there, we call ftp_readre...
```

[↑ Back to docs](ftp_c_docs.md)


## C

### `C4706`

```
#ifdef _MSC_VER
/* warning C4706: assignment within conditional expression */
#pragma warning(disable:4706)
```

[↑ Back to docs](ftp_c_docs.md)

### `CCC`

```
  "PROT",
  "CCC",
  "PWD",
```

[↑ Back to docs](ftp_c_docs.md)

### `CLIENTWRITE_BODY`

```

  if(!(type & CLIENTWRITE_BODY) ||
     data->conn->proto.ftpc.transfertype != 'A')
```

[↑ Back to docs](ftp_c_docs.md)

### `CLIENTWRITE_EOS`

```
    /* do not pass EOS when writing parts */
    int chunk_type = (type & ~CLIENTWRITE_EOS);
    const char *cp;
```

[↑ Back to docs](ftp_c_docs.md)

### `CLIENTWRITE_HEADER`

```
  /* Some replies from an FTP server are written to the client
   * as CLIENTWRITE_HEADER, formatted as if they came from a
   * HTTP conversation.
```

[↑ Back to docs](ftp_c_docs.md)

### `CONNECT`

```
   * as an FTP transfer might involve an HTTP proxy connection and
   * headers from CONNECT should not automatically be part of the
   * output. */
```

[↑ Back to docs](ftp_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftp_c_docs.md)

### `CRLFs`

```
#ifdef CURL_DO_LINEEND_CONV
       /* Most FTP servers do not adjust their file SIZE response for CRLFs,
        * so we will check to see if the disc...
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
      close_secondarysocket(data);
      return CURLE_ABORTED_BY_CALLBACK;
    }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_BAD_DOWNLOAD_RESUME`

```
                data->state.resume_from, filesize);
          return CURLE_BAD_DOWNLOAD_RESUME;
        }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_CHUNK_FAILED`

```
        case CURL_CHUNK_BGN_FUNC_FAIL:
          return CURLE_CHUNK_FAILED;
        }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_COULDNT_RESOLVE_PROXY`

```
      failf(data, "cannot resolve proxy host %s:%hu", host_name, connectport);
      return CURLE_COULDNT_RESOLVE_PROXY;
    }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_FILESIZE_EXCEEDED`

```
    failf(data, "Maximum file size exceeded");
    return CURLE_FILESIZE_EXCEEDED;
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_FTP_ACCEPT_FAILED`

```
    (void)Curl_GetFTPResponse(data, &nread, &ftpcode);
    return CURLE_FTP_ACCEPT_FAILED;
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_FTP_ACCEPT_TIMEOUT`

```
    failf(data, "Accept timeout occurred while waiting server connect");
    return CURLE_FTP_ACCEPT_TIMEOUT;
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_FTP_CANT_GET_HOST`

```
            ftpc->newhost, connectport);
      return CURLE_FTP_CANT_GET_HOST;
    }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_FTP_COULDNT_RETR_FILE`

```
        CURLE_REMOTE_FILE_NOT_FOUND:
        CURLE_FTP_COULDNT_RETR_FILE;
    }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_FTP_COULDNT_SET_TYPE`

```
    failf(data, "Couldn't set desired mode");
    return CURLE_FTP_COULDNT_SET_TYPE;
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_FTP_COULDNT_USE_REST`

```
        failf(data, "Could not seek stream");
        return CURLE_FTP_COULDNT_USE_REST;
      }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_FTP_PORT_FAILED`

```
    failf(data, "Error accept()ing server connect");
    return CURLE_FTP_PORT_FAILED;
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_FTP_PRET_FAILED`

```
        failf(data, "PRET command not accepted: %03d", ftpcode);
        return CURLE_FTP_PRET_FAILED;
      }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_FTP_WEIRD_227_FORMAT`

```
      failf(data, "Couldn't interpret the 227-response");
      return CURLE_FTP_WEIRD_227_FORMAT;
    }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_FTP_WEIRD_PASS_REPLY`

```
    failf(data, "ACCT rejected by server: %03d", ftpcode);
    result = CURLE_FTP_WEIRD_PASS_REPLY; /* FIX */
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_FTP_WEIRD_PASV_REPLY`

```
          failf(data, "Illegal port number in EPSV reply");
          return CURLE_FTP_WEIRD_PASV_REPLY;
        }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
      failf(data, "ACCT requested but none available");
      result = CURLE_LOGIN_DENIED;
    }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_OK`

```
  }
  return CURLE_OK;
}
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
    ftp_state(data, FTP_STOP);
    return CURLE_OPERATION_TIMEDOUT;
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!cmd)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_PARTIAL_FILE`

```
  case CURLE_FTP_COULDNT_RETR_FILE:
  case CURLE_PARTIAL_FILE:
  case CURLE_UPLOAD_FAILED:
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_QUOTE_ERROR`

```
        failf(data, "QUOT command failed with %03d", ftpcode);
        result = CURLE_QUOTE_ERROR;
      }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_RECV_ERROR`

```
              SOCKERRNO);
        return CURLE_RECV_ERROR;

```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_REMOTE_ACCESS_DENIED`

```
                                   to enter it */
          result = CURLE_REMOTE_ACCESS_DENIED;
        }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_REMOTE_DISK_FULL`

```
        failf(data, "Exceeded storage allocation");
        result = CURLE_REMOTE_DISK_FULL;
        break;
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_REMOTE_FILE_NOT_FOUND`

```
      failf(data, "The file does not exist");
      return CURLE_REMOTE_FILE_NOT_FOUND;
    }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
                (int)data->set.ftpsslauth);
          return CURLE_UNKNOWN_OPTION; /* we do not know what to do */
        }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_UPLOAD_FAILED`

```
    /* oops, we never close the sockets! */
    return CURLE_UPLOAD_FAILED;
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
    free(rawPath);
    return CURLE_URL_MALFORMAT;
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_USE_SSL_FAILED`

```
            /* we failed and bail out */
            return CURLE_USE_SSL_FAILED;
          }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```

    return CURLE_WEIRD_SERVER_REPLY;
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLE_WRITE_ERROR`

```
  case CURLE_REMOTE_FILE_NOT_FOUND:
  case CURLE_WRITE_ERROR:
    /* the connection stays alive fine even though this happened */
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLFILETYPE_FILE`

```

      if(finfo->filetype != CURLFILETYPE_FILE) {
        wildcard->state = CURLWC_SKIP;
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLFINFOFLAG_KNOWN_SIZE`

```

      if(finfo->flags & CURLFINFOFLAG_KNOWN_SIZE)
        ftpc->known_filesize = finfo->size;
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLFTPAUTH_DEFAULT`

```
        switch(data->set.ftpsslauth) {
        case CURLFTPAUTH_DEFAULT:
        case CURLFTPAUTH_SSL:
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLFTPAUTH_SSL`

```
        case CURLFTPAUTH_DEFAULT:
        case CURLFTPAUTH_SSL:
          ftpc->count2 = 1; /* add one to get next */
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLFTPAUTH_TLS`

```
          break;
        case CURLFTPAUTH_TLS:
          ftpc->count2 = -1; /* subtract one to get next */
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLFTPSSL_CCC_ACTIVE`

```
        result = Curl_ssl_cfilter_remove(data, FIRSTSOCKET,
          (data->set.ftp_ccc == CURLFTPSSL_CCC_ACTIVE));

```

[↑ Back to docs](ftp_c_docs.md)

### `CURLOPT_FTPSSLAUTH`

```
        default:
          failf(data, "unsupported parameter to CURLOPT_FTPSSLAUTH: %d",
                (int)data->set.ftpsslauth);
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLOPT_HEADER`

```
   * the body write callback when data->set.include_header is set
   * via CURLOPT_HEADER.
   * For historic reasons, FTP never played this game and e...
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLOPT_IGNORE_CONTENT_LENGTH`

```
               the received byte count exceeds the reported file size. Set
               option CURLOPT_IGNORE_CONTENT_LENGTH to 1 to enable this
   ...
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLPROTO_FTP`

```
  PORT_FTP,                        /* defport */
  CURLPROTO_FTP,                   /* protocol */
  CURLPROTO_FTP,                   /* family */
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLPROTO_FTPS`

```
  PORT_FTPS,                       /* defport */
  CURLPROTO_FTPS,                  /* protocol */
  CURLPROTO_FTP,                   /* family */
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLRESOLV_PENDING`

```
  rc = Curl_resolv(data, host, 0, FALSE, &h);
  if(rc == CURLRESOLV_PENDING)
    (void)Curl_resolver_wait_resolv(data, &h);
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLSOCKTYPE_ACCEPT`

```
                               s,
                               CURLSOCKTYPE_ACCEPT);
    Curl_set_in_callback(data, false);
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLUSESSL_ALL`

```
        if(data->set.use_ssl > CURLUSESSL_TRY)
          /* we failed and CURLUSESSL_CONTROL or CURLUSESSL_ALL is set */
          result = CURLE_USE_...
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLUSESSL_CONTROL`

```
        if(data->set.use_ssl > CURLUSESSL_TRY)
          /* we failed and CURLUSESSL_CONTROL or CURLUSESSL_ALL is set */
          result = CURLE_USE_...
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLUSESSL_TRY`

```
        /* 230 User logged in - already! Take as 220 if TLS required. */
        if(data->set.use_ssl <= CURLUSESSL_TRY ||
           conn->bits.ftp_u...
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLWC_CLEAN`

```
    if(last_slash[0] == '\0') {
      wildcard->state = CURLWC_CLEAN;
      result = ftp_parse_url_path(data);
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLWC_CLEAR`

```
    case CURLWC_ERROR:
    case CURLWC_CLEAR:
      if(wildcard->dtor) {
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLWC_DONE`

```

      wildcard->state = result ? CURLWC_ERROR : CURLWC_DONE;
      return result;
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLWC_DOWNLOADING`

```
      ftpwc->backup.file_descriptor = NULL;
      wildcard->state = CURLWC_DOWNLOADING;

```

[↑ Back to docs](ftp_c_docs.md)

### `CURLWC_ERROR`

```
        return result;
      wildcard->state = result ? CURLWC_ERROR : CURLWC_MATCHING;
      return result;
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLWC_INIT`

```
    switch(wildcard->state) {
    case CURLWC_INIT:
      result = init_wc_data(data);
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLWC_MATCHING`

```
        return result;
      wildcard->state = result ? CURLWC_ERROR : CURLWC_MATCHING;
      return result;
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLWC_SKIP`

```
                finfo->filename);
          wildcard->state = CURLWC_SKIP;
          continue;
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_CF_SSL_DISABLE`

```
                           conn->bits.ftp_use_data_ssl?
                           CURL_CF_SSL_ENABLE : CURL_CF_SSL_DISABLE);

```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_CF_SSL_ENABLE`

```
                           conn->bits.ftp_use_data_ssl?
                           CURL_CF_SSL_ENABLE : CURL_CF_SSL_DISABLE);

```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_CHUNK_BGN_FUNC_FAIL`

```
          continue;
        case CURL_CHUNK_BGN_FUNC_FAIL:
          return CURLE_CHUNK_FAILED;
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_CHUNK_BGN_FUNC_SKIP`

```
        switch(userresponse) {
        case CURL_CHUNK_BGN_FUNC_SKIP:
          infof(data, "Wildcard - \"%s\" skipped by user",
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_CSELECT_IN`

```
  default:
    if(socketstate & CURL_CSELECT_IN2) {
      infof(data, "Ready to accept data connection from server");
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_CSELECT_IN2`

```
  default:
    if(socketstate & CURL_CSELECT_IN2) {
      infof(data, "Ready to accept data connection from server");
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_CW_CONTENT_DECODE`

```
    result = Curl_cwriter_create(&ftp_lc_writer, data, &ftp_cw_lc,
                                 CURL_CW_CONTENT_DECODE);
    if(result)
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_DISABLE_FTP`

```

#ifndef CURL_DISABLE_FTP

```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_DISABLE_PROXY`

```
  if(conn->bits.ipv6
#ifndef CURL_DISABLE_PROXY
     && !(conn->bits.tunnel_proxy || conn->bits.socksproxy)
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#ifdef CURL_DISABLE_VERBOSE_STRINGS
#define ftp_pasv_verbose(a,b,c,d)  Curl_nop_stmt
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_DO_LINEEND_CONV`

```

#ifdef CURL_DO_LINEEND_CONV
/***********************************************************************
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
        if(filesize < -data->state.resume_from) {
          failf(data, "Offset (%" CURL_FORMAT_CURL_OFF_T
                ") was beyond file size (%"...
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_FTP_HTTPSTYLE_HEAD`

```
 * Until then you can test the effects of the removal by undefining the
 * following define named CURL_FTP_HTTPSTYLE_HEAD.
 */
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_READFUNC_ABORT`

```
          /* this checks for greater-than only to make sure that the
             CURL_READFUNC_ABORT return code still aborts */
          failf(data...
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_SEEKFUNC_CANTSEEK`

```
      curl_off_t passed = 0;
      if(seekerr != CURL_SEEKFUNC_CANTSEEK) {
        failf(data, "Could not seek stream");
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_SEEKFUNC_OK`

```
    /* => transfer as usual */
    int seekerr = CURL_SEEKFUNC_OK;

```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_SOCKET_BAD`

```
  curl_socket_t sock = conn->sock[SECONDARYSOCKET];
  curl_socket_t s = CURL_SOCKET_BAD;
#ifdef USE_IPV6
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_TIMECOND_IFMODSINCE`

```
      switch(data->set.timecondition) {
      case CURL_TIMECOND_IFMODSINCE:
      default:
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_TIMECOND_IFUNMODSINCE`

```
        break;
      case CURL_TIMECOND_IFUNMODSINCE:
        if(data->info.filetime > data->set.timevalue) {
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_TRC_FTP`

```
#ifdef DEBUGBUILD
    CURL_TRC_FTP(data, "[%s] -> [%s] (line %d)", FTP_DSTATE(data),
                 ftp_state_names[newstate], lineno);
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_XFER_RECV`

```
    /* FTP download: */
    Curl_xfer_setup2(data, CURL_XFER_RECV,
                     conn->proto.ftpc.retr_size_saved, TRUE);
```

[↑ Back to docs](ftp_c_docs.md)

### `CURL_XFER_SEND`

```

    Curl_xfer_setup2(data, CURL_XFER_SEND, -1, TRUE);
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `CURLcode`

```

static CURLcode ftp_sendquote(struct Curl_easy *data,
                              struct connectdata *conn,
```

[↑ Back to docs](ftp_c_docs.md)

### `CWD`

```
  "POSTQUOTE",
  "CWD",
  "MKD",
```

[↑ Back to docs](ftp_c_docs.md)

### `CWDs`

```

    ftpc->count2 = 0; /* count2 counts failed CWDs */

```

[↑ Back to docs](ftp_c_docs.md)

### `Cannot`

```
      else {
        /* Cannot identify server OS. Continue anyway and cross fingers. */
      }
```

[↑ Back to docs](ftp_c_docs.md)

### `Channel`

```
      if(data->set.ftp_ccc) {
        /* CCC - Clear Command Channel
         */
```

[↑ Back to docs](ftp_c_docs.md)

### `Check`

```
  timeout_ms = ftp_timeleft_accept(data);
  infof(data, "Checking for server connect");
  if(timeout_ms < 0) {
```

[↑ Back to docs](ftp_c_docs.md)

### `Checking`

```
  timeout_ms = ftp_timeleft_accept(data);
  infof(data, "Checking for server connect");
  if(timeout_ms < 0) {
```

[↑ Back to docs](ftp_c_docs.md)

### `Cleanup`

```
 *
 * Disconnect from an FTP server. Cleanup protocol-specific per-connection
 * resources. BLOCKING.
```

[↑ Back to docs](ftp_c_docs.md)

### `Clear`

```
      if(data->set.ftp_ccc) {
        /* CCC - Clear Command Channel
         */
```

[↑ Back to docs](ftp_c_docs.md)

### `Command`

```
      if(data->set.ftp_ccc) {
        /* CCC - Clear Command Channel
         */
```

[↑ Back to docs](ftp_c_docs.md)

### `Connect`

```
 *
 * AcceptServerConnect()
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `Connecting`

```
  Curl_printable_address(ai, buf, sizeof(buf));
  infof(data, "Connecting to %s (%s) port %d", newhost, buf, port);
}
```

[↑ Back to docs](ftp_c_docs.md)

### `Connection`

```
  }
  infof(data, "Connection accepted from server");
  /* when this happens within the DO state it is important that we mark us as
```

[↑ Back to docs](ftp_c_docs.md)

### `Content`

```
      int clbuflen = msnprintf(clbuf, sizeof(clbuf),
                "Content-Length: %" CURL_FORMAT_CURL_OFF_T "\r\n", filesize);
      result = clie...
```

[↑ Back to docs](ftp_c_docs.md)

### `Continue`

```
      else {
        /* Cannot identify server OS. Continue anyway and cross fingers. */
      }
```

[↑ Back to docs](ftp_c_docs.md)

### `Conversions`

```
 *
 * Lineend Conversions
 * On ASCII transfers, e.g. directory listings, we might get lines
```

[↑ Back to docs](ftp_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `Could`

```
      if(seekerr != CURL_SEEKFUNC_CANTSEEK) {
        failf(data, "Could not seek stream");
        return CURLE_FTP_COULDNT_USE_REST;
```

[↑ Back to docs](ftp_c_docs.md)

### `Couldn`

```
    if(!*str) {
      failf(data, "Couldn't interpret the 227-response");
      return CURLE_FTP_WEIRD_227_FORMAT;
```

[↑ Back to docs](ftp_c_docs.md)

### `Ctrl`

```
  if(response) {
    infof(data, "Ctrl conn has data while waiting for data conn");
    if(pp->overflow > 3) {
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_GetFTPResponse`

```
    infof(data, "There is negative response in cache while serv connect");
    (void)Curl_GetFTPResponse(data, &nread, &ftpcode);
    return CURLE_FTP...
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_addrinfo`

```
static void ftp_pasv_verbose(struct Curl_easy *data,
                             struct Curl_addrinfo *ai,
                             char *newhost...
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_client_write`

```
   * all its HEADERs to do that always. Set that flag during the
   * call to Curl_client_write() so it does the right thing.
   *
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_conn_cf_discard_all`

```
  Curl_conn_close(data, SECONDARYSOCKET);
  Curl_conn_cf_discard_all(data, data->conn, SECONDARYSOCKET);
}
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_conn_close`

```
  CURL_TRC_FTP(data, "[%s] closing DATA connection", FTP_DSTATE(data));
  Curl_conn_close(data, SECONDARYSOCKET);
  Curl_conn_cf_discard_all(data, dat...
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_conn_connect`

```
  }
  result = Curl_conn_connect(data, SECONDARYSOCKET, TRUE, &connected);
  if(result || !connected)
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_conn_data_pending`

```
    }
    else if(!Curl_conn_data_pending(data, FIRSTSOCKET)) {
      switch(SOCKET_READABLE(sockfd, interval_ms)) {
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_conn_ev_update_info`

```
    if(conn->bits.tcp_fastopen && !conn->bits.reuse && !ftpc->newhost[0]) {
      Curl_conn_ev_update_info(data, conn);
      Curl_safefree(ftpc->newh...
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_conn_is_connected`

```
               (conn->cfilter[SECONDARYSOCKET] &&
                !Curl_conn_is_connected(conn, SECONDARYSOCKET)));
    socks[0] = conn->sock[FIRSTSOC...
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_conn_is_ip_connected`

```
    result = Curl_conn_connect(data, SECONDARYSOCKET, FALSE, &connected);
    if(result || !Curl_conn_is_ip_connected(data, SECONDARYSOCKET)) {
      ...
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_conn_is_ssl`

```
  if(conn->bits.ftp_use_data_ssl && data->set.ftp_use_port &&
     !Curl_conn_is_ssl(conn, SECONDARYSOCKET)) {
    result = Curl_ssl_cfilter_add(data,...
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_conn_setup`

```

  result = Curl_conn_setup(data, conn, SECONDARYSOCKET, addr,
                           conn->bits.ftp_use_data_ssl?
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_conn_tcp_accepted_set`

```
  /* Replace any filter on SECONDARY with one listening on this socket */
  result = Curl_conn_tcp_accepted_set(data, conn, SECONDARYSOCKET, &s);
  if...
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_conn_tcp_listen_set`

```
  /* Replace any filter on SECONDARY with one listening on this socket */
  result = Curl_conn_tcp_listen_set(data, conn, SECONDARYSOCKET, &portsock);...
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_cwriter`

```
struct ftp_cw_lc_ctx {
  struct Curl_cwriter super;
  bool newline_pending;
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_cwriter_add`

```

    result = Curl_cwriter_add(data, ftp_lc_writer);
    if(result) {
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_cwriter_create`

```

    result = Curl_cwriter_create(&ftp_lc_writer, data, &ftp_cw_lc,
                                 CURL_CW_CONTENT_DECODE);
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_cwriter_def_close`

```
  ftp_cw_lc_write,
  Curl_cwriter_def_close,
  sizeof(struct ftp_cw_lc_ctx)
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_cwriter_def_init`

```
  NULL,
  Curl_cwriter_def_init,
  ftp_cw_lc_write,
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_cwriter_free`

```
    if(result) {
      Curl_cwriter_free(data, ftp_lc_writer);
      return result;
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_cwriter_write`

```
     data->conn->proto.ftpc.transfertype != 'A')
    return Curl_cwriter_write(data, writer->next, type, buf, blen);

```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_cwtype`

```

static const struct Curl_cwtype ftp_cw_lc = {
  "ftp-lineconv",
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_dns_entry`

```
  char *string_ftpport = data->set.str[STRING_FTPPORT];
  struct Curl_dns_entry *h = NULL;
  unsigned short port_min = 0;
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_dyn_addn`

```
                /* "quote-doubling" */
                result = Curl_dyn_addn(&out, &ptr[1], 1);
                ptr++;
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_dyn_free`

```
          /* could not get the path */
          Curl_dyn_free(&out);
          infof(data, "Failed to figure out path");
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_dyn_init`

```
        struct dynbuf out;
        Curl_dyn_init(&out, 1000);

```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_dyn_len`

```
  /* First check whether there is a cached response from server */
  if(Curl_dyn_len(&pp->recvbuf) && (*Curl_dyn_ptr(&pp->recvbuf) > '3')) {
    /* Da...
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_dyn_ptr`

```
  /* First check whether there is a cached response from server */
  if(Curl_dyn_len(&pp->recvbuf) && (*Curl_dyn_ptr(&pp->recvbuf) > '3')) {
    /* Da...
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_easy`

```
/* This is the ONLY way to change FTP state! */
static void _ftp_state(struct Curl_easy *data,
                       ftpstate newstate
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_expire`

```
    /* Add timeout to multi handle and break out of the loop */
    Curl_expire(data, data->set.accepttimeout ?
                data->set.accepttimeou...
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_fileinfo`

```

      /* we do not need the Curl_fileinfo of first file anymore */
      Curl_llist_remove(&wildcard->filelist, wildcard->filelist.head, NULL);
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_ftp_parselist`

```
  if(ftpwc && ftpwc->parser)
    Curl_ftp_parselist_data_free(&ftpwc->parser);
  free(ftpwc);
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_ftp_parselist_data_alloc`

```
  /* INITIALIZE parselist structure */
  ftpwc->parser = Curl_ftp_parselist_data_alloc();
  if(!ftpwc->parser) {
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_ftp_parselist_data_free`

```
  if(ftpwc && ftpwc->parser)
    Curl_ftp_parselist_data_free(&ftpwc->parser);
  free(ftpwc);
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_ftp_parselist_geterror`

```

      if(Curl_ftp_parselist_geterror(ftpwc->parser)) {
        /* error found in LIST parsing */
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_getdate_capped`

```
        /* now, convert this into a time() value: */
        data->info.filetime = Curl_getdate_capped(timebuf);
      }
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_gmtime`

```

        result = Curl_gmtime(filetime, &buffer);
        if(result)
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_ftp = {
  "ftp",                           /* scheme */
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_handler_ftp`

```

const struct Curl_handler Curl_handler_ftp = {
  "ftp",                           /* scheme */
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_handler_ftps`

```

const struct Curl_handler Curl_handler_ftps = {
  "ftps",                          /* scheme */
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_if2ip`

```
      /* attempt to get the address of the given interface name */
      switch(Curl_if2ip(conn->remote_addr->family,
#ifdef USE_IPV6
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_inet_ntop`

```
    case AF_INET6:
      r = Curl_inet_ntop(sa->sa_family, &sa6->sin6_addr, hbuf, sizeof(hbuf));
      break;
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_inet_pton`

```
#ifdef USE_IPV6
          if(Curl_inet_pton(AF_INET6, string_ftpport, &sa6->sin6_addr) == 1) {
            /* ipv6 */
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_ipv6_scope`

```
#ifdef USE_IPV6
                        Curl_ipv6_scope(&conn->remote_addr->sa_addr),
                        conn->scope_id,
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_llist_remove`

```
      /* we do not need the Curl_fileinfo of first file anymore */
      Curl_llist_remove(&wildcard->filelist, wildcard->filelist.head, NULL);

```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_memdup0`

```
          ;
        os = Curl_memdup0(start, ptr - start);
        if(!os)
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_month`

```
                  tm->tm_mday,
                  Curl_month[tm->tm_mon],
                  tm->tm_year + 1900,
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_nop_stmt`

```
#ifdef CURL_DISABLE_VERBOSE_STRINGS
#define ftp_pasv_verbose(a,b,c,d)  Curl_nop_stmt
#define FTP_CSTATE(c)   ""
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_now`

```

  now = Curl_now();

```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_pgrsSetDownloadCounter`

```
  Curl_pgrsSetUploadCounter(data, 0);
  Curl_pgrsSetDownloadCounter(data, 0);
  Curl_pgrsSetUploadSize(data, -1);
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_pgrsSetDownloadSize`

```
        if(ftpc->known_filesize != -1) {
          Curl_pgrsSetDownloadSize(data, ftpc->known_filesize);
          result = ftp_state_retr(data, ftpc-...
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```

  Curl_pgrsSetUploadCounter(data, 0);
  Curl_pgrsSetDownloadCounter(data, 0);
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_pgrsSetUploadSize`

```
       size prior to the actual upload. */
    Curl_pgrsSetUploadSize(data, data->state.infilesize);

```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_pgrsTime`

```
 * The start time is stored in progress.t_acceptdata - as set with
 * Curl_pgrsTime(..., TIMER_STARTACCEPT);
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_pgrsUpdate`

```
      case 0: /* timeout */
        if(Curl_pgrsUpdate(data))
          return CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_pp_disconnect`

```
  Curl_safefree(ftpc->server_os);
  Curl_pp_disconnect(pp);
  Curl_sec_end(conn);
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_pp_flushsend`

```
  if(pp->sendleft)
    return Curl_pp_flushsend(data, pp);

```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_pp_getsock`

```
{
  return Curl_pp_getsock(data, &conn->proto.ftpc.pp, socks);
}
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_pp_init`

```

  Curl_pp_init(pp); /* once per transfer */

```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_pp_readresp`

```
  int code;
  CURLcode result = Curl_pp_readresp(data, sockindex, pp, &code, size);

```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_pp_sendf`

```
{
  CURLcode result = Curl_pp_sendf(data,
                                  &conn->proto.ftpc.pp, "USER %s",
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_pp_state_timeout`

```
    /* check and reset timeout value every lap */
    timediff_t timeout = Curl_pp_state_timeout(data, pp, FALSE);
    timediff_t interval_ms;
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_pp_statemach`

```
  struct ftp_conn *ftpc = &conn->proto.ftpc;
  CURLcode result = Curl_pp_statemach(data, &ftpc->pp, FALSE, FALSE);

```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_printable_address`

```
     below */
  Curl_printable_address(ai, myhost, sizeof(myhost));

```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_proxy_connect`

```

  /* Curl_proxy_connect might have moved the protocol state */
  ftp = data->req.p.ftp;
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_range`

```

      result = Curl_range(data);

```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_raw_toupper`

```
    *type = 0;                     /* it was in the middle of the hostname */
    command = Curl_raw_toupper(type[6]);

```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_resolv`

```
  /* resolv ip/host to ip */
  rc = Curl_resolv(data, host, 0, FALSE, &h);
  if(rc == CURLRESOLV_PENDING)
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_resolv_unlock`

```
       to we can unlock it now already */
    Curl_resolv_unlock(data, h);
  } /* (h) */
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_resolver_wait_resolv`

```
  if(rc == CURLRESOLV_PENDING)
    (void)Curl_resolver_wait_resolv(data, &h);
  if(h) {
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_safefree`

```
  }
  Curl_safefree(ftpc->file);

```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_sec_end`

```
  Curl_pp_disconnect(pp);
  Curl_sec_end(conn);
  return CURLE_OK;
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_sec_login`

```

        if(Curl_sec_login(data, conn)) {
          failf(data, "secure login failed");
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_sec_read_msg`

```
    case 631:
      code = Curl_sec_read_msg(data, conn, buf, PROT_SAFE);
      break;
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_sec_request_prot`

```

        Curl_sec_request_prot(conn, "private");
        /* We set private first as default, in case the line below fails to
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_set_in_callback`

```
    /* activate callback for setting socket options */
    Curl_set_in_callback(data, true);
    error = data->set.fsockopt(data->set.sockopt_client,
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_sndbuf_init`

```
    /* set the SO_SNDBUF for the secondary socket for those who need it */
    Curl_sndbuf_init(conn->sock[SECONDARYSOCKET]);

```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_sockaddr_storage`

```
#include "parsedate.h" /* for the week day and month names */
#include "sockaddr.h" /* required for Curl_sockaddr_storage */
#include "multiif.h"
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_socket_check`

```
  else
    socketstate = Curl_socket_check(ctrl_sock, data_sock, CURL_SOCKET_BAD, 0);

```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_socket_close`

```
  if(portsock != CURL_SOCKET_BAD)
    Curl_socket_close(data, conn, portsock);
  return result;
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_socket_open`

```
  for(ai = res; ai; ai = ai->ai_next) {
    if(Curl_socket_open(data, ai, NULL, conn->transport, &portsock)) {
      error = SOCKERRNO;
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_ssl_cfilter_add`

```
     !Curl_conn_is_ssl(conn, SECONDARYSOCKET)) {
    result = Curl_ssl_cfilter_add(data, conn, SECONDARYSOCKET);
    if(result)
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_ssl_cfilter_remove`

```
         * the same... */
        result = Curl_ssl_cfilter_remove(data, FIRSTSOCKET,
          (data->set.ftp_ccc == CURLFTPSSL_CCC_ACTIVE));
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_strerror`

```
      failf(data, "getsockname() failed: %s",
            Curl_strerror(SOCKERRNO, buffer, sizeof(buffer)));
      goto out;
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_timediff`

```
    /* subtract elapsed time */
    timeout_ms -= Curl_timediff(now, data->progress.t_acceptdata);
    if(!timeout_ms)
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_timeleft`

```
  /* check if the generic timeout possibly is set shorter */
  other = Curl_timeleft(data, &now, FALSE);
  if(other && (other < timeout_ms))
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_urldecode`

```
    char *rawPath = NULL;
    result = Curl_urldecode(ftp->path, 0, &rawPath, NULL, REJECT_CTRL);
    if(result)
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_wkday`

```
                  "Last-Modified: %s, %02d %s %4d %02d:%02d:%02d GMT\r\n",
                  Curl_wkday[tm->tm_wday?tm->tm_wday-1:6],
                ...
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_xfer_setup2`

```

    Curl_xfer_setup2(data, CURL_XFER_SEND, -1, TRUE);
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `Curl_xfer_setup_nop`

```
        /* no data to transfer */
        Curl_xfer_setup_nop(data);

```

[↑ Back to docs](ftp_c_docs.md)


## D

### `DATA`

```
{
  CURL_TRC_FTP(data, "[%s] closing DATA connection", FTP_DSTATE(data));
  Curl_conn_close(data, SECONDARYSOCKET);
```

[↑ Back to docs](ftp_c_docs.md)

### `DEBUGASSERT`

```
  if(blen) {
    DEBUGASSERT(!ctx->newline_pending);
    return Curl_cwriter_write(data, writer->next, type, buf, blen);
```

[↑ Back to docs](ftp_c_docs.md)

### `DEBUGBUILD`

```
                       ftpstate newstate
#ifdef DEBUGBUILD
                       , int lineno
```

[↑ Back to docs](ftp_c_docs.md)

### `DEFAULT_ACCEPT_TIMEOUT`

```
{
  timediff_t timeout_ms = DEFAULT_ACCEPT_TIMEOUT;
  timediff_t other;
```

[↑ Back to docs](ftp_c_docs.md)

### `DOING`

```
      if(result && (ftpc->count1 == 0)) {
        *completep = -1; /* go back to DOING please */
        /* this is a EPSV connect failing, try PASV i...
```

[↑ Back to docs](ftp_c_docs.md)

### `DONE`

```
  PORT,
  DONE
} ftpport;
```

[↑ Back to docs](ftp_c_docs.md)

### `DO_MORE`

```
  /* when this happens within the DO state it is important that we mark us as
     not needing DO_MORE anymore */
  conn->bits.do_more = FALSE;
```

[↑ Back to docs](ftp_c_docs.md)

### `DOing`

```

/* called from multi.c while DOing */
static CURLcode ftp_doing(struct Curl_easy *data,
```

[↑ Back to docs](ftp_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `Data`

```
  if(Curl_dyn_len(&pp->recvbuf) && (*Curl_dyn_ptr(&pp->recvbuf) > '3')) {
    /* Data connection could not be established, let's return */
    infof(d...
```

[↑ Back to docs](ftp_c_docs.md)

### `Debugging`

```
     *
     * Debugging help from Salvatore Sorrentino on February 26, 2003.
     */
```

[↑ Back to docs](ftp_c_docs.md)

### `Determine`

```

    /* Determine if server can respond to REST command and therefore
       whether it supports range */
```

[↑ Back to docs](ftp_c_docs.md)

### `Disabling`

```

  infof(data, "Failed EPSV attempt. Disabling EPSV");
  /* disable it for next transfer */
```

[↑ Back to docs](ftp_c_docs.md)

### `Disconnect`

```
 *
 * Disconnect from an FTP server. Cleanup protocol-specific per-connection
 * resources. BLOCKING.
```

[↑ Back to docs](ftp_c_docs.md)


## E

### `EACCES`

```
      }
      if(error != EADDRINUSE && error != EACCES) {
        failf(data, "bind(port=%hu) failed: %s", port,
```

[↑ Back to docs](ftp_c_docs.md)

### `EADDRINUSE`

```
      }
      if(error != EADDRINUSE && error != EACCES) {
        failf(data, "bind(port=%hu) failed: %s", port,
```

[↑ Back to docs](ftp_c_docs.md)

### `EADDRNOTAVAIL`

```
      error = SOCKERRNO;
      if(possibly_non_local && (error == EADDRNOTAVAIL)) {
        /* The requested bind address is not local. Use the addres...
```

[↑ Back to docs](ftp_c_docs.md)

### `EOS`

```
  while(blen) {
    /* do not pass EOS when writing parts */
    int chunk_type = (type & ~CLIENTWRITE_EOS);
```

[↑ Back to docs](ftp_c_docs.md)

### `EPRT`

```
typedef enum {
  EPRT,
  PORT,
```

[↑ Back to docs](ftp_c_docs.md)

### `EPSV`

```

    EPSV is RFC2428, expect:
    229 Entering Extended Passive Mode (|||port|)
```

[↑ Back to docs](ftp_c_docs.md)

### `EXPIRE_FTP_ACCEPT`

```
                data->set.accepttimeout: DEFAULT_ACCEPT_TIMEOUT,
                EXPIRE_FTP_ACCEPT);
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `EndOfStream`

```
  else if(type & CLIENTWRITE_EOS) {
    /* EndOfStream, if we have a trailing cr, now is the time to write it */
    if(ctx->newline_pending) {
```

[↑ Back to docs](ftp_c_docs.md)

### `Entering`

```
    PASV is RFC959, expect:
    227 Entering Passive Mode (a1,a2,a3,a4,p1,p2)

```

[↑ Back to docs](ftp_c_docs.md)

### `Entry`

```
            ftpc->entrypath = dir; /* remember this */
            infof(data, "Entry path is '%s'", ftpc->entrypath);
            /* also save it whe...
```

[↑ Back to docs](ftp_c_docs.md)

### `Error`

```
  if(CURL_SOCKET_BAD == s) {
    failf(data, "Error accept()ing server connect");
    return CURLE_FTP_PORT_FAILED;
```

[↑ Back to docs](ftp_c_docs.md)

### `Example`

```
       *
       * Example D above makes this parsing a little tricky */
      char *bytes;
```

[↑ Back to docs](ftp_c_docs.md)

### `Exceeded`

```
      case 552:
        failf(data, "Exceeded storage allocation");
        result = CURLE_REMOTE_DISK_FULL;
```

[↑ Back to docs](ftp_c_docs.md)

### `Extended`

```
    EPSV is RFC2428, expect:
    229 Entering Extended Passive Mode (|||port|)

```

[↑ Back to docs](ftp_c_docs.md)


## F

### `FALLTHROUGH`

```
     * fallback as if in complete failure */
    FALLTHROUGH();
  default:       /* by default, an error means the control connection is
```

[↑ Back to docs](ftp_c_docs.md)

### `FALSE`

```
      data->state.crlf_conversions++;
      ctx->newline_pending = FALSE;
    }
```

[↑ Back to docs](ftp_c_docs.md)

### `FIRSTSOCKET`

```
  struct connectdata *conn = data->conn;
  curl_socket_t ctrl_sock = conn->sock[FIRSTSOCKET];
  curl_socket_t data_sock = conn->sock[SECONDARYSOCKET];
```

[↑ Back to docs](ftp_c_docs.md)

### `FIX`

```
    failf(data, "ACCT rejected by server: %03d", ftpcode);
    result = CURLE_FTP_WEIRD_PASS_REPLY; /* FIX */
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `FSM`

```
  }
  else { /* no wildcard FSM needed */
    result = ftp_parse_url_path(data);
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP`

```

#ifndef CURL_DISABLE_FTP

```

[↑ Back to docs](ftp_c_docs.md)

### `FTPFILE_MULTICWD`

```
  if(data->set.ftp_filemethod == FTPFILE_NOCWD)
    data->set.ftp_filemethod = FTPFILE_MULTICWD;

```

[↑ Back to docs](ftp_c_docs.md)

### `FTPFILE_NOCWD`

```
  else {
    /* FTPFILE_NOCWD with full path: expect ftpc->cwddone! */
    DEBUGASSERT((data->set.ftp_filemethod != FTPFILE_NOCWD) ||
```

[↑ Back to docs](ftp_c_docs.md)

### `FTPFILE_SINGLECWD`

```

    case FTPFILE_SINGLECWD:
      slashPos = strrchr(rawPath, '/');
```

[↑ Back to docs](ftp_c_docs.md)

### `FTPS`

```
/*
 * FTPS protocol handler.
 */
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_ACCT`

```
      if(!result)
        ftp_state(data, FTP_ACCT);
    }
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_AUTH`

```
        if(!result)
          ftp_state(data, FTP_AUTH);
      }
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_CCC`

```
        if(!result)
          ftp_state(data, FTP_CCC);
      }
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_CSTATE`

```
#define ftp_pasv_verbose(a,b,c,d)  Curl_nop_stmt
#define FTP_CSTATE(c)   ""
#define FTP_DSTATE(d)   ""
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_CWD`

```
      if(!result)
        ftp_state(data, FTP_CWD);
    }
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_DSTATE`

```
#define FTP_CSTATE(c)   ""
#define FTP_DSTATE(d)   ""
#else /* CURL_DISABLE_VERBOSE_STRINGS */
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_LIST`

```
  if(!result)
    ftp_state(data, FTP_LIST);

```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_LIST_TYPE`

```
    result = ftp_state_size(data, conn);
  else if(instate == FTP_LIST_TYPE)
    result = ftp_state_list(data);
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_MDTM`

```
    if(!result)
      ftp_state(data, FTP_MDTM);
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_MKD`

```
          if(!result)
            ftp_state(data, FTP_MKD);
        }
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_NAMEFMT`

```
          ftpc->server_os = os;
          ftp_state(data, FTP_NAMEFMT);
          break;
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_PASS`

```
    if(!result)
      ftp_state(data, FTP_PASS);
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_PASV`

```
    ftpc->count1 = modeoff;
    ftp_state(data, FTP_PASV);
    infof(data, "Connect data stream passively");
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_PBSZ`

```
    if(!result)
      ftp_state(data, FTP_PBSZ);
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_PORT`

```
    failf(data, "Error accept()ing server connect");
    return CURLE_FTP_PORT_FAILED;
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_POSTQUOTE`

```
    break;
  case FTP_POSTQUOTE:
    item = data->set.postquote;
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_PRET`

```
      if(!result)
        ftp_state(data, FTP_PRET);
    }
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_PROT`

```
      if(!result)
        ftp_state(data, FTP_PROT);
      break;
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_PWD`

```
  if(!result)
    ftp_state(data, FTP_PWD);

```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_QUIT`

```

    case FTP_QUIT:
    default:
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_QUOTE`

```

/* This is called after the FTP_QUOTE state is passed.

```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_REST`

```
    if(!result)
      ftp_state(data, FTP_REST);
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_RETR`

```
    /* still possibly do PRE QUOTE jobs */
    ftp_state(data, FTP_RETR_PREQUOTE);
    result = ftp_state_quote(data, TRUE, FTP_RETR_PREQUOTE);
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_RETR_PREQUOTE`

```
    /* still possibly do PRE QUOTE jobs */
    ftp_state(data, FTP_RETR_PREQUOTE);
    result = ftp_state_quote(data, TRUE, FTP_RETR_PREQUOTE);
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_RETR_REST`

```
    if(!result)
      ftp_state(data, FTP_RETR_REST);
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_RETR_SIZE`

```
            if(!result)
              ftp_state(data, FTP_RETR_SIZE);
          }
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_RETR_TYPE`

```
    result = ftp_state_list(data);
  else if(instate == FTP_RETR_TYPE)
    result = ftp_state_retr_prequote(data);
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_SIZE`

```
    if(!result)
      ftp_state(data, FTP_SIZE);
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_STOP`

```
  conn->proto.ftpc.pp.pending_resp = TRUE; /* expect server response */
  ftp_state(data, FTP_STOP);

```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_STOR`

```

  if(conn->proto.ftpc.state_saved == FTP_STOR) {
    /* When we know we are uploading a specified file, we can get the file
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_STOR_PREQUOTE`

```
  /* We have sent the TYPE, now we must send the list of prequote strings */
  return ftp_state_quote(data, TRUE, FTP_STOR_PREQUOTE);
}
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_STOR_SIZE`

```
      if(!result)
        ftp_state(data, FTP_STOR_SIZE);
      return result;
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_STOR_TYPE`

```
    result = ftp_state_retr_prequote(data);
  else if(instate == FTP_STOR_TYPE)
    result = ftp_state_stor_prequote(data);
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_SYST`

```
            data->state.most_recent_ftp_entrypath = ftpc->entrypath;
            ftp_state(data, FTP_SYST);
            break;
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_TYPE`

```
       must set the proper type before we check the size */
    result = ftp_nb_type(data, conn, data->state.prefer_ascii, FTP_TYPE);
    if(result)
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_USER`

```
    ftpc->ftp_trying_alternative = FALSE;
    ftp_state(data, FTP_USER);
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `FTP_WAIT220`

```
    switch(ftpc->state) {
    case FTP_WAIT220:
      if(ftpcode == 230) {
```

[↑ Back to docs](ftp_c_docs.md)

### `Failed`

```
             CURL_READFUNC_ABORT return code still aborts */
          failf(data, "Failed to read data");
          return CURLE_FTP_COULDNT_USE_REST...
```

[↑ Back to docs](ftp_c_docs.md)

### `Failure`

```
      if(result) {
        failf(data, "Failure sending EPRT command: %s",
              curl_easy_strerror(result));
```

[↑ Back to docs](ftp_c_docs.md)

### `February`

```
     *
     * Debugging help from Salvatore Sorrentino on February 26, 2003.
     */
```

[↑ Back to docs](ftp_c_docs.md)

### `File`

```
      if(data->state.infilesize <= 0) {
        infof(data, "File already completely uploaded");

```

[↑ Back to docs](ftp_c_docs.md)

### `First`

```

  /* First check whether there is a cached response from server */
  if(Curl_dyn_len(&pp->recvbuf) && (*Curl_dyn_ptr(&pp->recvbuf) > '3')) {
```

[↑ Back to docs](ftp_c_docs.md)

### `For`

```

/* For the FTP "protocol connect" and "doing" phases only */
static int ftp_getsock(struct Curl_easy *data,
```

[↑ Back to docs](ftp_c_docs.md)

### `Forbid`

```
      if(pp->overflow)
        return CURLE_WEIRD_SERVER_REPLY; /* Forbid pipelining in response. */

```

[↑ Back to docs](ftp_c_docs.md)

### `Force`

```
        if(strcasecompare(os, "OS/400")) {
          /* Force OS400 name format 1. */
          result = Curl_pp_sendf(data, &ftpc->pp, "%s", "SITE NA...
```

[↑ Back to docs](ftp_c_docs.md)

### `Format`

```
    {
      /* we got a time. Format should be: "YYYYMMDDHHMMSS[.sss]" where the
         last .sss part is optional and means fractions of a second *...
```

[↑ Back to docs](ftp_c_docs.md)

### `Found`

```
     *
     * Found reply-strings include:
     * "227 Entering Passive Mode (127,0,0,1,4,51)"
```

[↑ Back to docs](ftp_c_docs.md)


## G

### `GETSOCK_READSOCK`

```
     * via its adjust_pollset() */
    return GETSOCK_READSOCK(0);
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `GMT`

```
        msnprintf(timebuf, sizeof(timebuf),
                  "%04d%02d%02d %02d:%02d:%02d GMT",
                  year, month, day, hour, minute, sec...
```

[↑ Back to docs](ftp_c_docs.md)

### `Get`

```
    infof(data, "There is negative response in cache while serv connect");
    (void)Curl_GetFTPResponse(data, &nread, &ftpcode);
    return CURLE_FTP...
```

[↑ Back to docs](ftp_c_docs.md)

### `Getting`

```
    if(instate != FTP_LIST)
      infof(data, "Getting file with size: %" CURL_FORMAT_CURL_OFF_T,
            size);
```

[↑ Back to docs](ftp_c_docs.md)

### `Got`

```
             the data socket. */
          infof(data, "Got 226 before data activity");
          *received = TRUE;
```

[↑ Back to docs](ftp_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](ftp_c_docs.md)

### `HAVE_GSSAPI`

```

#ifdef HAVE_GSSAPI
  {
```

[↑ Back to docs](ftp_c_docs.md)

### `HAVE_NETDB_H`

```
#endif
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](ftp_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](ftp_c_docs.md)

### `HEADER`

```

  /* If we have selected NOBODY and HEADER, it means that we only want file
     information. Which in FTP cannot be much more than the file size and
```

[↑ Back to docs](ftp_c_docs.md)

### `HEADERs`

```
   * For historic reasons, FTP never played this game and expects
   * all its HEADERs to do that always. Set that flag during the
   * call to Curl_c...
```

[↑ Back to docs](ftp_c_docs.md)

### `HTTP`

```
#include "escape.h"
#include "http.h" /* for HTTP proxy tunnel stuff */
#include "ftp.h"
```

[↑ Back to docs](ftp_c_docs.md)

### `Here`

```
  /*
    Here's the executive summary on what to do:

```

[↑ Back to docs](ftp_c_docs.md)

### `However`

```
   * connected to the remote host. When using proxy tunneling, this
   * means the tunnel needs to have been establish. However, we
   * can not expec...
```

[↑ Back to docs](ftp_c_docs.md)


## I

### `IF2IP_AF_NOT_SUPPORTED`

```
          break;
        case IF2IP_AF_NOT_SUPPORTED:
          goto out;
```

[↑ Back to docs](ftp_c_docs.md)

### `IF2IP_FOUND`

```
          goto out;
        case IF2IP_FOUND:
          host = hbuf; /* use the hbuf for hostname */
```

[↑ Back to docs](ftp_c_docs.md)

### `IF2IP_NOT_FOUND`

```
                        ipstr, hbuf, sizeof(hbuf))) {
        case IF2IP_NOT_FOUND:
          /* not an interface, use the given string as hostname in...
```

[↑ Back to docs](ftp_c_docs.md)

### `INET_ADDRSTRLEN`

```
#endif
#ifndef INET_ADDRSTRLEN
#define INET_ADDRSTRLEN 16
```

[↑ Back to docs](ftp_c_docs.md)

### `INITIALIZE`

```

  /* INITIALIZE parselist structure */
  ftpwc->parser = Curl_ftp_parselist_data_alloc();
```

[↑ Back to docs](ftp_c_docs.md)

### `IPv4`

```
    if((PORT == fcmd) && sa->sa_family != AF_INET)
      /* PORT is IPv4 only */
      continue;
```

[↑ Back to docs](ftp_c_docs.md)

### `IPv6`

```
  if(!conn->bits.ftp_use_eprt && conn->bits.ipv6)
    /* EPRT is disabled but we are connected to a IPv6 host, so we ignore the
       request and ena...
```

[↑ Back to docs](ftp_c_docs.md)

### `ISDIGIT`

```
   given string */
#define STATUSCODE(line) (ISDIGIT(line[0]) && ISDIGIT(line[1]) &&       \
                          ISDIGIT(line[2]))
```

[↑ Back to docs](ftp_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `Illegal`

```
        else if(num > 0xffff) {
          failf(data, "Illegal port number in EPSV reply");
          return CURLE_FTP_WEIRD_PASV_REPLY;
```

[↑ Back to docs](ftp_c_docs.md)

### `InitiateTransfer`

```
 *
 * InitiateTransfer()
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `Input`

```
 *
 * Input argument is already checked for validity.
 */
```

[↑ Back to docs](ftp_c_docs.md)

### `Instructs`

```
    /* Set resume file transfer offset */
    infof(data, "Instructs server to resume from offset %"
          CURL_FORMAT_CURL_OFF_T, data->state.res...
```

[↑ Back to docs](ftp_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ftp_c_docs.md)


## L

### `LASTLINE`

```
/* macro to check for the last line in an FTP server response */
#define LASTLINE(line) (STATUSCODE(line) && (' ' == line[3]))

```

[↑ Back to docs](ftp_c_docs.md)

### `LFs`

```
#ifdef CURL_DO_LINEEND_CONV
       /* Most FTP servers do not adjust their file SIZE response for CRLFs,
        * so we will check to see if the disc...
```

[↑ Back to docs](ftp_c_docs.md)

### `LIST`

```
  "TYPE",
  "LIST_TYPE",
  "RETR_TYPE",
```

[↑ Back to docs](ftp_c_docs.md)

### `LIST_TYPE`

```
  "TYPE",
  "LIST_TYPE",
  "RETR_TYPE",
```

[↑ Back to docs](ftp_c_docs.md)

### `LPSV`

```

    LPSV is RFC1639, expect:
    228 Entering Long Passive Mode (4,4,a1,a2,a3,a4,2,p1,p2)
```

[↑ Back to docs](ftp_c_docs.md)

### `Last`

```
        headerbuflen = msnprintf(headerbuf, sizeof(headerbuf),
                  "Last-Modified: %s, %02d %s %4d %02d:%02d:%02d GMT\r\n",
            ...
```

[↑ Back to docs](ftp_c_docs.md)

### `Leave`

```
             control connection before traffic on the data connection has been
             noticed. Leave the 226 in there and use this as a trigger ...
```

[↑ Back to docs](ftp_c_docs.md)

### `Length`

```
      int clbuflen = msnprintf(clbuf, sizeof(clbuf),
                "Content-Length: %" CURL_FORMAT_CURL_OFF_T "\r\n", filesize);
      result = clie...
```

[↑ Back to docs](ftp_c_docs.md)

### `Let`

```

    /* Let's read off the proper amount of bytes from the input. */
    if(data->set.seek_func) {
```

[↑ Back to docs](ftp_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `Lineend`

```
 *
 * Lineend Conversions
 * On ASCII transfers, e.g. directory listings, we might get lines
```

[↑ Back to docs](ftp_c_docs.md)

### `Local`

```

/* Local API functions */
#ifndef DEBUGBUILD
```

[↑ Back to docs](ftp_c_docs.md)

### `Long`

```
    LPSV is RFC1639, expect:
    228 Entering Long Passive Mode (4,4,a1,a2,a3,a4,2,p1,p2)

```

[↑ Back to docs](ftp_c_docs.md)


## M

### `MAX_IPADR_LEN`

```
  curl_socket_t portsock = CURL_SOCKET_BAD;
  char myhost[MAX_IPADR_LEN + 1] = "";

```

[↑ Back to docs](ftp_c_docs.md)

### `MDTM`

```
  "MKD",
  "MDTM",
  "TYPE",
```

[↑ Back to docs](ftp_c_docs.md)

### `MKD`

```
  "CWD",
  "MKD",
  "MDTM",
```

[↑ Back to docs](ftp_c_docs.md)

### `MORE`

```
  /* when this happens within the DO state it is important that we mark us as
     not needing DO_MORE anymore */
  conn->bits.do_more = FALSE;
```

[↑ Back to docs](ftp_c_docs.md)

### `MUST`

```

    Specifically, the PROT command MUST be preceded by a PBSZ
    command and a PBSZ command MUST be preceded by a successful
```

[↑ Back to docs](ftp_c_docs.md)

### `Maxdownload`

```

    infof(data, "Maxdownload = %" CURL_FORMAT_CURL_OFF_T,
          data->req.maxdownload);
```

[↑ Back to docs](ftp_c_docs.md)

### `Maximum`

```
  if(data->set.max_filesize && (filesize > data->set.max_filesize)) {
    failf(data, "Maximum file size exceeded");
    return CURLE_FILESIZE_EXCEEDE...
```

[↑ Back to docs](ftp_c_docs.md)

### `Mode`

```
    PASV is RFC959, expect:
    227 Entering Passive Mode (a1,a2,a3,a4,p1,p2)

```

[↑ Back to docs](ftp_c_docs.md)

### `Modified`

```
        headerbuflen = msnprintf(headerbuf, sizeof(headerbuf),
                  "Last-Modified: %s, %02d %s %4d %02d:%02d:%02d GMT\r\n",
            ...
```

[↑ Back to docs](ftp_c_docs.md)

### `Most`

```
#ifdef CURL_DO_LINEEND_CONV
       /* Most FTP servers do not adjust their file SIZE response for CRLFs,
        * so we will check to see if the disc...
```

[↑ Back to docs](ftp_c_docs.md)


## N

### `NAMEFMT`

```
  "SYST",
  "NAMEFMT",
  "QUOTE",
```

[↑ Back to docs](ftp_c_docs.md)

### `NATs`

```
     * but lower the timeout as sometimes this connection has died while the
     * data has been transferred. This happens when doing through NATs et...
```

[↑ Back to docs](ftp_c_docs.md)

### `NI_MAXHOST`

```

#ifndef NI_MAXHOST
#define NI_MAXHOST 1025
```

[↑ Back to docs](ftp_c_docs.md)

### `NLST`

```
                               data->set.str[STRING_CUSTOMREQUEST]:
                               (data->state.list_only?"NLST":"LIST"));
      else ...
```

[↑ Back to docs](ftp_c_docs.md)

### `NOBODY`

```
/*
 * NOTE: back in the old days, we added code in the FTP code that made NOBODY
 * requests on files respond with headers passed to the client/stdout...
```

[↑ Back to docs](ftp_c_docs.md)

### `NOCWD`

```
  else {
    /* FTPFILE_NOCWD with full path: expect ftpc->cwddone! */
    DEBUGASSERT((data->set.ftp_filemethod != FTPFILE_NOCWD) ||
```

[↑ Back to docs](ftp_c_docs.md)

### `NOTE`

```
/*
 * NOTE: back in the old days, we added code in the FTP code that made NOBODY
 * requests on files respond with headers passed to the client/stdout...
```

[↑ Back to docs](ftp_c_docs.md)

### `NULL`

```
  ftp_domore_getsock,              /* domore_getsock */
  ZERO_NULL,                       /* perform_getsock */
  ftp_disconnect,                  /*...
```

[↑ Back to docs](ftp_c_docs.md)

### `Name`

```
      if(ftpcode == 250) {
        /* Name format change successful: reload initial path. */
        ftp_state_pwd(data, conn);
```

[↑ Back to docs](ftp_c_docs.md)

### `Note`

```
      if(data->set.krb) {
        /* If not anonymous login, try a secure login. Note that this
           procedure is still BLOCKING. */
```

[↑ Back to docs](ftp_c_docs.md)

### `Nothing`

```
        }
        /* Nothing special for the target server. */
        /* remember target server OS */
```

[↑ Back to docs](ftp_c_docs.md)

### `Notice`

```
   *
   * Notice that we cannot enable this flag for FTP in general,
   * as an FTP transfer might involve an HTTP proxy connection and
```

[↑ Back to docs](ftp_c_docs.md)

### `Nov`

```

        /* format: "Tue, 15 Nov 1994 12:45:26" */
        headerbuflen = msnprintf(headerbuf, sizeof(headerbuf),
```

[↑ Back to docs](ftp_c_docs.md)

### `Now`

```
        }
        /* Now store the number of bytes we are expected to download */
        ftp->downloadsize = filesize-data->state.resume_from;
```

[↑ Back to docs](ftp_c_docs.md)


## O

### `ONLY`

```

/* This is the ONLY way to change FTP state! */
static void _ftp_state(struct Curl_easy *data,
```

[↑ Back to docs](ftp_c_docs.md)

### `OS400`

```
             adjustments. For example, this is the case when connecting to
             an OS400 FTP server: this server supports two name syntaxes,
 ...
```

[↑ Back to docs](ftp_c_docs.md)

### `Offset`

```
        if(filesize < -data->state.resume_from) {
          failf(data, "Offset (%" CURL_FORMAT_CURL_OFF_T
                ") was beyond file size (%"...
```

[↑ Back to docs](ftp_c_docs.md)

### `OpenSSL`

```
   * We cannot read just one byte per read() and then go back to select() as
   * the OpenSSL read() does not grok that properly.
   *
```

[↑ Back to docs](ftp_c_docs.md)

### `Opening`

```
      A;
      150 Opening BINARY mode data connection for /etc/passwd (2241
      bytes).  (ok, the file is being transferred)
```

[↑ Back to docs](ftp_c_docs.md)


## P

### `PASS`

```
  "USER",
  "PASS",
  "ACCT",
```

[↑ Back to docs](ftp_c_docs.md)

### `PASV`

```
  "PRET",
  "PASV",
  "LIST",
```

[↑ Back to docs](ftp_c_docs.md)

### `PBSZ`

```
  "ACCT",
  "PBSZ",
  "PROT",
```

[↑ Back to docs](ftp_c_docs.md)

### `PF_INET6`

```

#ifdef PF_INET6
  if(!conn->bits.ftp_use_epsv && conn->bits.ipv6)
```

[↑ Back to docs](ftp_c_docs.md)

### `PINGPONG_SETUP`

```

  PINGPONG_SETUP(pp, ftp_statemachine, ftp_endofresp);

```

[↑ Back to docs](ftp_c_docs.md)

### `PORT`

```
  "RETR_REST",
  "PORT",
  "PRET",
```

[↑ Back to docs](ftp_c_docs.md)

### `PORT_FTP`

```
  ZERO_NULL,                       /* attach connection */
  PORT_FTP,                        /* defport */
  CURLPROTO_FTP,                   /* prot...
```

[↑ Back to docs](ftp_c_docs.md)

### `PORT_FTPS`

```
  ZERO_NULL,                       /* attach connection */
  PORT_FTPS,                       /* defport */
  CURLPROTO_FTPS,                  /* prot...
```

[↑ Back to docs](ftp_c_docs.md)

### `POSTQUOTE`

```
  "STOR_PREQUOTE",
  "POSTQUOTE",
  "CWD",
```

[↑ Back to docs](ftp_c_docs.md)

### `PPTRANSFER_BODY`

```

  if(ftp->transfer != PPTRANSFER_BODY) {
    /* does not transfer any data */
```

[↑ Back to docs](ftp_c_docs.md)

### `PPTRANSFER_INFO`

```

  if((ftp->transfer == PPTRANSFER_INFO) && ftpc->file) {
    /* if a "head"-like request is being made (on a file) */
```

[↑ Back to docs](ftp_c_docs.md)

### `PPTRANSFER_NONE`

```
         * ftp_done() because we did not transfer anything! */
        ftp->transfer = PPTRANSFER_NONE;

```

[↑ Back to docs](ftp_c_docs.md)

### `PRE`

```
  "QUOTE",
  "RETR_PREQUOTE",
  "STOR_PREQUOTE",
```

[↑ Back to docs](ftp_c_docs.md)

### `PRET`

```
  "PORT",
  "PRET",
  "PASV",
```

[↑ Back to docs](ftp_c_docs.md)

### `PROT`

```
  "PBSZ",
  "PROT",
  "CCC",
```

[↑ Back to docs](ftp_c_docs.md)

### `PROTECTION`

```
  if(conn->bits.ftp_use_control_ssl) {
    /* PBSZ = PROTECTION BUFFER SIZE.

```

[↑ Back to docs](ftp_c_docs.md)

### `PROTOPT_CLOSEACTION`

```
  CURLPROTO_FTP,                   /* family */
  PROTOPT_DUAL | PROTOPT_CLOSEACTION | PROTOPT_NEEDSPWD |
  PROTOPT_NOURLQUERY | PROTOPT_PROXY_AS_HTTP...
```

[↑ Back to docs](ftp_c_docs.md)

### `PROTOPT_DUAL`

```
  CURLPROTO_FTP,                   /* family */
  PROTOPT_DUAL | PROTOPT_CLOSEACTION | PROTOPT_NEEDSPWD |
  PROTOPT_NOURLQUERY | PROTOPT_PROXY_AS_HTTP...
```

[↑ Back to docs](ftp_c_docs.md)

### `PROTOPT_NEEDSPWD`

```
  CURLPROTO_FTP,                   /* family */
  PROTOPT_DUAL | PROTOPT_CLOSEACTION | PROTOPT_NEEDSPWD |
  PROTOPT_NOURLQUERY | PROTOPT_PROXY_AS_HTTP...
```

[↑ Back to docs](ftp_c_docs.md)

### `PROTOPT_NOURLQUERY`

```
  PROTOPT_DUAL | PROTOPT_CLOSEACTION | PROTOPT_NEEDSPWD |
  PROTOPT_NOURLQUERY | PROTOPT_PROXY_AS_HTTP |
  PROTOPT_WILDCARD /* flags */
```

[↑ Back to docs](ftp_c_docs.md)

### `PROTOPT_PROXY_AS_HTTP`

```
  PROTOPT_DUAL | PROTOPT_CLOSEACTION | PROTOPT_NEEDSPWD |
  PROTOPT_NOURLQUERY | PROTOPT_PROXY_AS_HTTP |
  PROTOPT_WILDCARD /* flags */
```

[↑ Back to docs](ftp_c_docs.md)

### `PROTOPT_SSL`

```
  CURLPROTO_FTP,                   /* family */
  PROTOPT_SSL | PROTOPT_DUAL | PROTOPT_CLOSEACTION |
  PROTOPT_NEEDSPWD | PROTOPT_NOURLQUERY | PROTOPT...
```

[↑ Back to docs](ftp_c_docs.md)

### `PROTOPT_WILDCARD`

```
  PROTOPT_NOURLQUERY | PROTOPT_PROXY_AS_HTTP |
  PROTOPT_WILDCARD /* flags */
};
```

[↑ Back to docs](ftp_c_docs.md)

### `PROT_CONFIDENTIAL`

```
    case 633:
      code = Curl_sec_read_msg(data, conn, buf, PROT_CONFIDENTIAL);
      break;
```

[↑ Back to docs](ftp_c_docs.md)

### `PROT_PRIVATE`

```
    case 632:
      code = Curl_sec_read_msg(data, conn, buf, PROT_PRIVATE);
      break;
```

[↑ Back to docs](ftp_c_docs.md)

### `PROT_SAFE`

```
    case 631:
      code = Curl_sec_read_msg(data, conn, buf, PROT_SAFE);
      break;
```

[↑ Back to docs](ftp_c_docs.md)

### `PWD`

```
  "CCC",
  "PWD",
  "SYST",
```

[↑ Back to docs](ftp_c_docs.md)

### `Parse`

```
 *
 * Parse the URL path into separate path components.
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `Parsing`

```

  infof(data, "Wildcard - Parsing started");
  return CURLE_OK;
```

[↑ Back to docs](ftp_c_docs.md)

### `Partial`

```
      infof(data, "partial download completed, closing connection");
      connclose(conn, "Partial download with no ability to check");
      return ...
```

[↑ Back to docs](ftp_c_docs.md)

### `Passive`

```
    PASV is RFC959, expect:
    227 Entering Passive Mode (a1,a2,a3,a4,p1,p2)

```

[↑ Back to docs](ftp_c_docs.md)

### `Password`

```
  if((ftpcode == 331) && (ftpc->state == FTP_USER)) {
    /* 331 Password required for ...
       (the server requires to send the user's password too...
```

[↑ Back to docs](ftp_c_docs.md)

### `Performs`

```
 *
 * Performs all commands done before a regular transfer between a local and a
 * remote host.
```

[↑ Back to docs](ftp_c_docs.md)

### `Permission`

```
  case 550: /* 550 is used for several different problems, e.g.
               "No such file or directory" or "Permission denied".
               It d...
```

[↑ Back to docs](ftp_c_docs.md)

### `Preparing`

```
  *connected = FALSE;
  infof(data, "Preparing for accepting server on data port");

```

[↑ Back to docs](ftp_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](ftp_c_docs.md)


## Q

### `QUIT`

```
  "STOR",
  "QUIT"
};
```

[↑ Back to docs](ftp_c_docs.md)

### `QUOT`

```
  "NAMEFMT",
  "QUOTE",
  "RETR_PREQUOTE",
```

[↑ Back to docs](ftp_c_docs.md)

### `QUOTE`

```
  "NAMEFMT",
  "QUOTE",
  "RETR_PREQUOTE",
```

[↑ Back to docs](ftp_c_docs.md)


## R

### `REJECT_CTRL`

```
    char *rawPath = NULL;
    result = Curl_urldecode(ftp->path, 0, &rawPath, NULL, REJECT_CTRL);
    if(result)
```

[↑ Back to docs](ftp_c_docs.md)

### `REST`

```
  "STOR_SIZE",
  "REST",
  "RETR_REST",
```

[↑ Back to docs](ftp_c_docs.md)

### `RETR`

```
  "QUOTE",
  "RETR_PREQUOTE",
  "STOR_PREQUOTE",
```

[↑ Back to docs](ftp_c_docs.md)

### `RETR_PREQUOTE`

```
  "QUOTE",
  "RETR_PREQUOTE",
  "STOR_PREQUOTE",
```

[↑ Back to docs](ftp_c_docs.md)

### `RETR_REST`

```
  "REST",
  "RETR_REST",
  "PORT",
```

[↑ Back to docs](ftp_c_docs.md)

### `RETR_SIZE`

```
  "SIZE",
  "RETR_SIZE",
  "STOR_SIZE",
```

[↑ Back to docs](ftp_c_docs.md)

### `RETR_TYPE`

```
  "LIST_TYPE",
  "RETR_TYPE",
  "STOR_TYPE",
```

[↑ Back to docs](ftp_c_docs.md)

### `RFC`

```
      /*
       * Two fine examples from RFC2428;
       *
```

[↑ Back to docs](ftp_c_docs.md)

### `RFC1639`

```

    LPSV is RFC1639, expect:
    228 Entering Long Passive Mode (4,4,a1,a2,a3,a4,2,p1,p2)
```

[↑ Back to docs](ftp_c_docs.md)

### `RFC2228`

```

      /* RFC2228 (page 5) says:
       *
```

[↑ Back to docs](ftp_c_docs.md)

### `RFC2428`

```
      /*
       * Two fine examples from RFC2428;
       *
```

[↑ Back to docs](ftp_c_docs.md)

### `RFC959`

```

    PASV is RFC959, expect:
    227 Entering Passive Mode (a1,a2,a3,a4,p1,p2)
```

[↑ Back to docs](ftp_c_docs.md)

### `Ready`

```
    if(socketstate & CURL_CSELECT_IN2) {
      infof(data, "Ready to accept data connection from server");
      *received = TRUE;
```

[↑ Back to docs](ftp_c_docs.md)

### `Received`

```
 *
 * ReceivedServerConnect()
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `ReceivedServerConnect`

```
 *
 * ReceivedServerConnect()
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `Remembering`

```
    if(ftpc->prevpath)
      infof(data, "Remembering we are in dir \"%s\"", ftpc->prevpath);
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `Replace`

```
  (void)curlx_nonblock(s, TRUE); /* enable non-blocking */
  /* Replace any filter on SECONDARY with one listening on this socket */
  result = Curl_c...
```

[↑ Back to docs](ftp_c_docs.md)

### `Reply`

```

        /* Reply format is like
           257<space>[rubbish]"<directory-name>"<space><commentary> and the
```

[↑ Back to docs](ftp_c_docs.md)

### `Request`

```

  /* Requested time of file or time-depended transfer? */
  if((data->set.get_filetime || data->set.timecondition) && ftpc->file) {
```

[↑ Back to docs](ftp_c_docs.md)

### `Requested`

```

  /* Requested time of file or time-depended transfer? */
  if((data->set.get_filetime || data->set.timecondition) && ftpc->file) {
```

[↑ Back to docs](ftp_c_docs.md)

### `Return`

```
{
  /* Returns the control connection IP address.
     If a proxy tunnel is used, returns the original hostname instead, because
```

[↑ Back to docs](ftp_c_docs.md)

### `Returns`

```
{
  /* Returns the control connection IP address.
     If a proxy tunnel is used, returns the original hostname instead, because
```

[↑ Back to docs](ftp_c_docs.md)


## S

### `SD_BOTH`

```
#ifdef _WIN32_WCE
  shutdown(conn->sock[SECONDARYSOCKET], 2);  /* SD_BOTH */
#endif
```

[↑ Back to docs](ftp_c_docs.md)

### `SECONDARY`

```
  CURL_TRC_FTP(data, "[%s] closing DATA connection", FTP_DSTATE(data));
  Curl_conn_close(data, SECONDARYSOCKET);
  Curl_conn_cf_discard_all(data, dat...
```

[↑ Back to docs](ftp_c_docs.md)

### `SECONDARYSOCKET`

```
  CURL_TRC_FTP(data, "[%s] closing DATA connection", FTP_DSTATE(data));
  Curl_conn_close(data, SECONDARYSOCKET);
  Curl_conn_cf_discard_all(data, dat...
```

[↑ Back to docs](ftp_c_docs.md)

### `SEEK_SET`

```
      seekerr = data->set.seek_func(data->set.seek_client,
                                    data->state.resume_from, SEEK_SET);
      Curl_set_in_c...
```

[↑ Back to docs](ftp_c_docs.md)

### `SITE`

```
          /* Force OS400 name format 1. */
          result = Curl_pp_sendf(data, &ftpc->pp, "%s", "SITE NAMEFMT 1");
          if(result) {
```

[↑ Back to docs](ftp_c_docs.md)

### `SIZE`

```
  "STOR_TYPE",
  "SIZE",
  "RETR_SIZE",
```

[↑ Back to docs](ftp_c_docs.md)

### `SOCKERRNO`

```
        failf(data, "FTP response aborted due to select/poll error: %d",
              SOCKERRNO);
        return CURLE_RECV_ERROR;
```

[↑ Back to docs](ftp_c_docs.md)

### `SOCKET_READABLE`

```
    else if(!Curl_conn_data_pending(data, FIRSTSOCKET)) {
      switch(SOCKET_READABLE(sockfd, interval_ms)) {
      case -1: /* select() error, stop ...
```

[↑ Back to docs](ftp_c_docs.md)

### `SO_SNDBUF`

```

    /* set the SO_SNDBUF for the secondary socket for those who need it */
    Curl_sndbuf_init(conn->sock[SECONDARYSOCKET]);
```

[↑ Back to docs](ftp_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `SSL`

```

#ifdef USE_SSL
/*
```

[↑ Back to docs](ftp_c_docs.md)

### `START`

```
 * The start time is stored in progress.t_acceptdata - as set with
 * Curl_pgrsTime(..., TIMER_STARTACCEPT);
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `STATUSCODE`

```
   given string */
#define STATUSCODE(line) (ISDIGIT(line[0]) && ISDIGIT(line[1]) &&       \
                          ISDIGIT(line[2]))
```

[↑ Back to docs](ftp_c_docs.md)

### `STOP`

```
static const char * const ftp_state_names[]={
  "STOP",
  "WAIT220",
```

[↑ Back to docs](ftp_c_docs.md)

### `STOR`

```
  "RETR_PREQUOTE",
  "STOR_PREQUOTE",
  "POSTQUOTE",
```

[↑ Back to docs](ftp_c_docs.md)

### `STOR_PREQUOTE`

```
  "RETR_PREQUOTE",
  "STOR_PREQUOTE",
  "POSTQUOTE",
```

[↑ Back to docs](ftp_c_docs.md)

### `STOR_SIZE`

```
  "RETR_SIZE",
  "STOR_SIZE",
  "REST",
```

[↑ Back to docs](ftp_c_docs.md)

### `STOR_TYPE`

```
  "RETR_TYPE",
  "STOR_TYPE",
  "SIZE",
```

[↑ Back to docs](ftp_c_docs.md)

### `STRERROR_LEN`

```
  bool possibly_non_local = TRUE;
  char buffer[STRERROR_LEN];
  char *addr = NULL;
```

[↑ Back to docs](ftp_c_docs.md)

### `STRING_CUSTOMREQUEST`

```
        result = Curl_pp_sendf(data, &ftpc->pp, "PRET %s",
                               data->set.str[STRING_CUSTOMREQUEST]?
                       ...
```

[↑ Back to docs](ftp_c_docs.md)

### `STRING_FTPPORT`

```
  char *host = NULL;
  char *string_ftpport = data->set.str[STRING_FTPPORT];
  struct Curl_dns_entry *h = NULL;
```

[↑ Back to docs](ftp_c_docs.md)

### `STRING_FTP_ACCOUNT`

```
  else if(ftpcode == 332) {
    if(data->set.str[STRING_FTP_ACCOUNT]) {
      result = Curl_pp_sendf(data, &ftpc->pp, "ACCT %s",
```

[↑ Back to docs](ftp_c_docs.md)

### `STRING_FTP_ALTERNATIVE_TO_USER`

```

    if(data->set.str[STRING_FTP_ALTERNATIVE_TO_USER] &&
       !ftpc->ftp_trying_alternative) {
```

[↑ Back to docs](ftp_c_docs.md)

### `STRING_KRB_LEVEL`

```
           set a valid level */
        Curl_sec_request_prot(conn, data->set.str[STRING_KRB_LEVEL]);

```

[↑ Back to docs](ftp_c_docs.md)

### `SYST`

```
  "PWD",
  "SYST",
  "NAMEFMT",
```

[↑ Back to docs](ftp_c_docs.md)

### `Salvatore`

```
     *
     * Debugging help from Salvatore Sorrentino on February 26, 2003.
     */
```

[↑ Back to docs](ftp_c_docs.md)

### `Save`

```

  /* Save the time we start accepting server connect */
  Curl_pgrsTime(data, TIMER_STARTACCEPT);
```

[↑ Back to docs](ftp_c_docs.md)

### `Scan`

```
    /*
     * Scan for a sequence of six comma-separated numbers and use them as
     * IP+port indicators.
```

[↑ Back to docs](ftp_c_docs.md)

### `Send`

```

  /* Send any post-transfer QUOTE strings? */
  if(!status && !result && !premature && data->set.postquote)
```

[↑ Back to docs](ftp_c_docs.md)

### `Server`

```
 *
 * AcceptServerConnect()
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `Service`

```
  if(421 == code) {
    /* 421 means "Service not available, closing control connection." and FTP
     * servers use it to signal that idle session ti...
```

[↑ Back to docs](ftp_c_docs.md)

### `Set`

```
       size prior to the actual upload. */
    Curl_pgrsSetUploadSize(data, data->state.infilesize);

```

[↑ Back to docs](ftp_c_docs.md)

### `Since`

```
    /*
     * Since this function is blocking, we need to wait here for input on the
     * connection and only then we call the response reading func...
```

[↑ Back to docs](ftp_c_docs.md)

### `Skip`

```

    /* Skip count1 items in the linked list */
    while((i< ftpc->count1) && item) {
```

[↑ Back to docs](ftp_c_docs.md)

### `Skipping`

```
    else {
      infof(data, "Skipping time comparison");
    }
```

[↑ Back to docs](ftp_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftp_c_docs.md)

### `Some`

```

    /* Some servers return different sizes for different modes, and thus we
       must set the proper type before we check the size */
```

[↑ Back to docs](ftp_c_docs.md)

### `Sorrentino`

```
     *
     * Debugging help from Salvatore Sorrentino on February 26, 2003.
     */
```

[↑ Back to docs](ftp_c_docs.md)

### `Specifically`

```

    Specifically, the PROT command MUST be preceded by a PBSZ
    command and a PBSZ command MUST be preceded by a successful
```

[↑ Back to docs](ftp_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `Step`

```

  /* Step 1, figure out what is requested,
   * accepted format :
```

[↑ Back to docs](ftp_c_docs.md)


## T

### `TIMER_STARTACCEPT`

```
 * The start time is stored in progress.t_acceptdata - as set with
 * Curl_pgrsTime(..., TIMER_STARTACCEPT);
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `TLS`

```
    command and a PBSZ command MUST be preceded by a successful
    security data exchange (the TLS negotiation in this case)

```

[↑ Back to docs](ftp_c_docs.md)

### `TRUE`

```
    blen = blen - chunk_len - 1;
    ctx->newline_pending = TRUE;
  }
```

[↑ Back to docs](ftp_c_docs.md)

### `TYPE`

```
  "MDTM",
  "TYPE",
  "LIST_TYPE",
```

[↑ Back to docs](ftp_c_docs.md)

### `Take`

```
      if(ftpcode == 230) {
        /* 230 User logged in - already! Take as 220 if TLS required. */
        if(data->set.use_ssl <= CURLUSESSL_TRY ||
```

[↑ Back to docs](ftp_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftp_c_docs.md)

### `Then`

```
      if(!result)
        /* Then continue as normal */
        result = ftp_state_pwd(data, conn);
```

[↑ Back to docs](ftp_c_docs.md)

### `There`

```
    /* Data connection could not be established, let's return */
    infof(data, "There is negative response in cache while serv connect");
    (void)...
```

[↑ Back to docs](ftp_c_docs.md)

### `They`

```
    /* already in a state so skip the initial commands.
       They are only done to kickstart the do_more state */
    result = ftp_multi_statemach(d...
```

[↑ Back to docs](ftp_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftp_c_docs.md)

### `Thus`

```
 * REST is the last command in the chain of commands when a "head"-like
 * request is made. Thus, if an actual transfer is to be made this is where we...
```

[↑ Back to docs](ftp_c_docs.md)

### `Timeout`

```
      ftpc->ctl_valid = FALSE; /* mark control connection as bad */
      connclose(conn, "Timeout or similar in FTP DONE operation"); /* close */
   ...
```

[↑ Back to docs](ftp_c_docs.md)

### `Transfer`

```
 *
 * InitiateTransfer()
 *
```

[↑ Back to docs](ftp_c_docs.md)

### `Try`

```
#endif
    /* Try binding the given address. */
    if(bind(portsock, sa, sslen) ) {
```

[↑ Back to docs](ftp_c_docs.md)

### `Tue`

```

        /* format: "Tue, 15 Nov 1994 12:45:26" */
        headerbuflen = msnprintf(headerbuf, sizeof(headerbuf),
```

[↑ Back to docs](ftp_c_docs.md)

### `Two`

```
      /*
       * Two fine examples from RFC2428;
       *
```

[↑ Back to docs](ftp_c_docs.md)


## U

### `UNREACHABLE`

```
  }
  /* UNREACHABLE */
}
```

[↑ Back to docs](ftp_c_docs.md)

### `URL`

```

#ifndef CURL_DISABLE_FTP

```

[↑ Back to docs](ftp_c_docs.md)

### `URLs`

```

  /* FTP URLs support an extension like ";type=<typecode>" that
   * we will try to get now! */
```

[↑ Back to docs](ftp_c_docs.md)

### `USER`

```
  "AUTH",
  "USER",
  "PASS",
```

[↑ Back to docs](ftp_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
