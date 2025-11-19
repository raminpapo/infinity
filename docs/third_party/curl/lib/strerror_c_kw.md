# Keywords Index: strerror.c

**Source:** `third_party/curl/lib/strerror.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strerror_c_docs.md)

### `API`

```

  case CURLE_RECURSIVE_API_CALL:
    return "API function called from within callback";
```

[↑ Back to docs](strerror_c_docs.md)

### `Accepting`

```
  case CURLE_FTP_ACCEPT_TIMEOUT:
    return "FTP: Accepting server connect has timed out";

```

[↑ Back to docs](strerror_c_docs.md)

### `Access`

```
  case CURLE_REMOTE_ACCESS_DENIED:
    return "Access denied to remote resource";

```

[↑ Back to docs](strerror_c_docs.md)

### `Address`

```
  case WSAEAFNOSUPPORT:
    p = "Address family not supported";
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `Answer`

```
    /* getXbyY() errors (already handled in herrmsg):
     * Authoritative Answer: Host not found */
  case WSAHOST_NOT_FOUND:
```

[↑ Back to docs](strerror_c_docs.md)

### `Authoritative`

```
    /* getXbyY() errors (already handled in herrmsg):
     * Authoritative Answer: Host not found */
  case WSAHOST_NOT_FOUND:
```

[↑ Back to docs](strerror_c_docs.md)

### `aborted`

```
  case CURLE_ABORTED_BY_CALLBACK:
    return "Operation was aborted by an application callback";

```

[↑ Back to docs](strerror_c_docs.md)

### `about`

```
  /*
   * By using a switch, gcc -Wall will complain about enum values
   * which do not appear, helping keep this function up-to-date.
```

[↑ Back to docs](strerror_c_docs.md)

### `accept`

```
  case CURLE_FTP_PRET_FAILED:
    return "FTP: The server did not accept the PRET command.";

```

[↑ Back to docs](strerror_c_docs.md)

### `access`

```
  case CURLE_SSL_CACERT_BADFILE:
    return "Problem with the SSL CA cert (path? access rights?)";

```

[↑ Back to docs](strerror_c_docs.md)

### `added`

```
  case CURLM_ADDED_ALREADY:
    return "The easy handle is already added to a multi handle";

```

[↑ Back to docs](strerror_c_docs.md)

### `address`

```
  case CURLUE_BAD_IPV6:
    return "Bad IPv6 address";

```

[↑ Back to docs](strerror_c_docs.md)

### `again`

```
  case CURLE_SSL_ISSUER_ERROR:
    return "Issuer check against peer certificate failed";

```

[↑ Back to docs](strerror_c_docs.md)

### `against`

```
  case CURLE_SSL_ISSUER_ERROR:
    return "Issuer check against peer certificate failed";

```

[↑ Back to docs](strerror_c_docs.md)

### `alen`

```
  const char *p;
  size_t alen;
#endif
```

[↑ Back to docs](strerror_c_docs.md)

### `alert`

```
              "SEC_E_ILLEGAL_MESSAGE (0x%08X) - This error usually occurs "
              "when a fatal SSL/TLS alert is received (e.g. handshake fail...
```

[↑ Back to docs](strerror_c_docs.md)

### `allocation`

```
  case CURLE_REMOTE_DISK_FULL:
    return "Disk full or allocation exceeded";

```

[↑ Back to docs](strerror_c_docs.md)

### `allowed`

```
  case CURLE_TOO_LARGE:
    return "A value or data field grew larger than allowed";

```

[↑ Back to docs](strerror_c_docs.md)

### `already`

```
  case CURLE_REMOTE_FILE_EXISTS:
    return "Remote file already exists";

```

[↑ Back to docs](strerror_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strerror_c_docs.md)

### `always`

```
  * The glibc-style strerror_r() only *might* use the buffer we pass to
  * the function, but it always returns the error message as a pointer,
  * so...
```

[↑ Back to docs](strerror_c_docs.md)

### `amount`

```
  case CURLE_TOO_MANY_REDIRECTS:
    return "Number of redirects hit maximum amount";

```

[↑ Back to docs](strerror_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strerror_c_docs.md)

### `any`

```
   * A table would not have the same benefit. Most compilers will generate
   * code very similar to a table in any case, so there is little performan...
```

[↑ Back to docs](strerror_c_docs.md)

### `anyways`

```
   * gain from a table. Something is broken for the user's application,
   * anyways, so does it matter how fast it _does not_ work?
   *
```

[↑ Back to docs](strerror_c_docs.md)

### `appear`

```
   * By using a switch, gcc -Wall will complain about enum values
   * which do not appear, helping keep this function up-to-date.
   * By using gcc -...
```

[↑ Back to docs](strerror_c_docs.md)

### `application`

```
  case CURLE_WRITE_ERROR:
    return "Failed writing received data to disk/application";

```

[↑ Back to docs](strerror_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strerror_c_docs.md)

### `argument`

```
  case CURLE_BAD_FUNCTION_ARGUMENT:
    return "A libcurl function was given a bad argument";

```

[↑ Back to docs](strerror_c_docs.md)

### `arguments`

```
  case WSAEINVAL:
    p = "Invalid arguments";
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `attempted`

```
  case CURLE_ECH_REQUIRED:
    return "ECH attempted but failed";

```

[↑ Back to docs](strerror_c_docs.md)

### `authentication`

```
  case CURLE_AUTH_ERROR:
    return "An authentication function returned an error";

```

[↑ Back to docs](strerror_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](strerror_c_docs.md)


## B

### `Bad`

```
  case CURLUE_BAD_LOGIN:
    return "Bad login part";

```

[↑ Back to docs](strerror_c_docs.md)

### `Blocking`

```
  case WSAEALREADY:
    p = "Blocking call in progress";
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `bad`

```
  case CURLE_URL_MALFORMAT:
    return "URL using bad/illegal format or missing URL";

```

[↑ Back to docs](strerror_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strerror_c_docs.md)

### `because`

```
  case CURLUE_URLDECODE:
    return "URL decode error, most likely because of rubbish in the input";

```

[↑ Back to docs](strerror_c_docs.md)

### `been`

```
  case WSAENETRESET:
    p = "Network has been reset";
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `before`

```
  case CURLE_UPLOAD_FAILED:
    return "Upload failed (at start/before it took off)";

```

[↑ Back to docs](strerror_c_docs.md)

### `benefit`

```
   *
   * A table would not have the same benefit. Most compilers will generate
   * code very similar to a table in any case, so there is little perf...
```

[↑ Back to docs](strerror_c_docs.md)

### `between`

```
  case CURLUE_BAD_PORT_NUMBER:
    return "Port number was not a decimal number between 0 and 65535";

```

[↑ Back to docs](strerror_c_docs.md)

### `bind`

```
  case CURLE_LDAP_CANNOT_BIND:
    return "LDAP: cannot bind";

```

[↑ Back to docs](strerror_c_docs.md)

### `binding`

```
  case CURLE_INTERFACE_FAILED:
    return "Failed binding local connection end";

```

[↑ Back to docs](strerror_c_docs.md)

### `block`

```
  case WSAEWOULDBLOCK:
    p = "Call would block";
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `break`

```
  case CURL_LAST:
    break;
  }
```

[↑ Back to docs](strerror_c_docs.md)

### `broken`

```
   * code very similar to a table in any case, so there is little performance
   * gain from a table. Something is broken for the user's application,
...
```

[↑ Back to docs](strerror_c_docs.md)

### `buf`

```
static const char *
get_winsock_error(int err, char *buf, size_t len)
{
```

[↑ Back to docs](strerror_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strerror_c_docs.md)

### `CRL`

```

  case CURLE_SSL_CRL_BADFILE:
    return "Failed to load CRL file (path? access rights?, format?)";
```

[↑ Back to docs](strerror_c_docs.md)

### `CRT`

```
 * order of preference when trying to match error codes:
 * CRT (errno), Winsock (WSAGetLastError), Windows API (GetLastError).
 *
```

[↑ Back to docs](strerror_c_docs.md)

### `CRYPT_E_NOT_IN_REVOCATION_DATABASE`

```
    SEC2TXT(CRYPT_E_REVOCATION_OFFLINE);
    SEC2TXT(CRYPT_E_NOT_IN_REVOCATION_DATABASE);
    SEC2TXT(SEC_E_ALGORITHM_MISMATCH);
```

[↑ Back to docs](strerror_c_docs.md)

### `CRYPT_E_NO_REVOCATION_CHECK`

```
    SEC2TXT(CRYPT_E_NO_REVOCATION_DLL);
    SEC2TXT(CRYPT_E_NO_REVOCATION_CHECK);
    SEC2TXT(CRYPT_E_REVOCATION_OFFLINE);
```

[↑ Back to docs](strerror_c_docs.md)

### `CRYPT_E_NO_REVOCATION_DLL`

```
    SEC2TXT(CRYPT_E_REVOKED);
    SEC2TXT(CRYPT_E_NO_REVOCATION_DLL);
    SEC2TXT(CRYPT_E_NO_REVOCATION_CHECK);
```

[↑ Back to docs](strerror_c_docs.md)

### `CRYPT_E_REVOCATION_OFFLINE`

```
    SEC2TXT(CRYPT_E_NO_REVOCATION_CHECK);
    SEC2TXT(CRYPT_E_REVOCATION_OFFLINE);
    SEC2TXT(CRYPT_E_NOT_IN_REVOCATION_DATABASE);
```

[↑ Back to docs](strerror_c_docs.md)

### `CRYPT_E_REVOKED`

```
#define SEC2TXT(sec) case sec: txt = #sec; break
    SEC2TXT(CRYPT_E_REVOKED);
    SEC2TXT(CRYPT_E_NO_REVOCATION_DLL);
```

[↑ Back to docs](strerror_c_docs.md)

### `CSeq`

```
  case CURLE_RTSP_CSEQ_ERROR:
    return "RTSP CSeq mismatch or invalid CSeq";

```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```

  case CURLE_ABORTED_BY_CALLBACK:
    return "Operation was aborted by an application callback";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_AGAIN`

```

  case CURLE_AGAIN:
    return "Socket not ready for send/recv";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_AUTH_ERROR`

```

  case CURLE_AUTH_ERROR:
    return "An authentication function returned an error";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```

  case CURLE_BAD_CONTENT_ENCODING:
    return "Unrecognized or bad HTTP Content or Transfer-Encoding";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_BAD_DOWNLOAD_RESUME`

```

  case CURLE_BAD_DOWNLOAD_RESUME:
    return "Could not resume download";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```

  case CURLE_BAD_FUNCTION_ARGUMENT:
    return "A libcurl function was given a bad argument";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_CHUNK_FAILED`

```

  case CURLE_CHUNK_FAILED:
    return "Chunk callback failed";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```

  case CURLE_COULDNT_CONNECT:
    return "Could not connect to server";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_COULDNT_RESOLVE_HOST`

```

  case CURLE_COULDNT_RESOLVE_HOST:
    return "Could not resolve hostname";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_COULDNT_RESOLVE_PROXY`

```

  case CURLE_COULDNT_RESOLVE_PROXY:
    return "Could not resolve proxy name";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_ECH_REQUIRED`

```

  case CURLE_ECH_REQUIRED:
    return "ECH attempted but failed";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_FAILED_INIT`

```

  case CURLE_FAILED_INIT:
    return "Failed initialization";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_FILESIZE_EXCEEDED`

```

  case CURLE_FILESIZE_EXCEEDED:
    return "Maximum file size exceeded";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_FILE_COULDNT_READ_FILE`

```

  case CURLE_FILE_COULDNT_READ_FILE:
    return "Could not read a file:// file";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_FTP_ACCEPT_FAILED`

```

  case CURLE_FTP_ACCEPT_FAILED:
    return "FTP: The server failed to connect to data port";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_FTP_ACCEPT_TIMEOUT`

```

  case CURLE_FTP_ACCEPT_TIMEOUT:
    return "FTP: Accepting server connect has timed out";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_FTP_BAD_FILE_LIST`

```

  case CURLE_FTP_BAD_FILE_LIST:
    return "Unable to parse FTP file list";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_FTP_CANT_GET_HOST`

```

  case CURLE_FTP_CANT_GET_HOST:
    return "FTP: cannot figure out the host in the PASV response";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_FTP_COULDNT_RETR_FILE`

```

  case CURLE_FTP_COULDNT_RETR_FILE:
    return "FTP: could not retrieve (RETR failed) the specified file";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_FTP_COULDNT_SET_TYPE`

```

  case CURLE_FTP_COULDNT_SET_TYPE:
    return "FTP: could not set file type";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_FTP_COULDNT_USE_REST`

```

  case CURLE_FTP_COULDNT_USE_REST:
    return "FTP: command REST failed";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_FTP_PORT_FAILED`

```

  case CURLE_FTP_PORT_FAILED:
    return "FTP: command PORT failed";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_FTP_PRET_FAILED`

```

  case CURLE_FTP_PRET_FAILED:
    return "FTP: The server did not accept the PRET command.";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_FTP_WEIRD_227_FORMAT`

```

  case CURLE_FTP_WEIRD_227_FORMAT:
    return "FTP: unknown 227 response format";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_FTP_WEIRD_PASS_REPLY`

```

  case CURLE_FTP_WEIRD_PASS_REPLY:
    return "FTP: unknown PASS reply";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_FTP_WEIRD_PASV_REPLY`

```

  case CURLE_FTP_WEIRD_PASV_REPLY:
    return "FTP: unknown PASV reply";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_FUNCTION_NOT_FOUND`

```

  case CURLE_FUNCTION_NOT_FOUND:
    return "A required function in the library was not found";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_GOT_NOTHING`

```

  case CURLE_GOT_NOTHING:
    return "Server returned nothing (no headers, no data)";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_HTTP2`

```

  case CURLE_HTTP2:
    return "Error in the HTTP2 framing layer";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_HTTP2_STREAM`

```

  case CURLE_HTTP2_STREAM:
    return "Stream error in the HTTP/2 framing layer";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_HTTP3`

```

  case CURLE_HTTP3:
    return "HTTP/3 error";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_HTTP_POST_ERROR`

```

  case CURLE_HTTP_POST_ERROR:
    return "Internal problem setting up the POST";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_HTTP_RETURNED_ERROR`

```

  case CURLE_HTTP_RETURNED_ERROR:
    return "HTTP response code said error";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_INTERFACE_FAILED`

```

  case CURLE_INTERFACE_FAILED:
    return "Failed binding local connection end";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_LDAP_CANNOT_BIND`

```

  case CURLE_LDAP_CANNOT_BIND:
    return "LDAP: cannot bind";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_LDAP_SEARCH_FAILED`

```

  case CURLE_LDAP_SEARCH_FAILED:
    return "LDAP: search failed";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_LOGIN_DENIED`

```

  case CURLE_LOGIN_DENIED:
    return "Login denied";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```

  case CURLE_NOT_BUILT_IN:
    return "A requested feature, protocol or option was not found built-in in"
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_NO_CONNECTION_AVAILABLE`

```

  case CURLE_NO_CONNECTION_AVAILABLE:
    return "The max connection limit is reached";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_OBSOLETE20`

```
    /* error codes not used by current libcurl */
  case CURLE_OBSOLETE20:
  case CURLE_OBSOLETE24:
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_OBSOLETE24`

```
  case CURLE_OBSOLETE20:
  case CURLE_OBSOLETE24:
  case CURLE_OBSOLETE29:
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_OBSOLETE29`

```
  case CURLE_OBSOLETE24:
  case CURLE_OBSOLETE29:
  case CURLE_OBSOLETE32:
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_OBSOLETE32`

```
  case CURLE_OBSOLETE29:
  case CURLE_OBSOLETE32:
  case CURLE_OBSOLETE40:
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_OBSOLETE40`

```
  case CURLE_OBSOLETE32:
  case CURLE_OBSOLETE40:
  case CURLE_OBSOLETE44:
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_OBSOLETE44`

```
  case CURLE_OBSOLETE40:
  case CURLE_OBSOLETE44:
  case CURLE_OBSOLETE46:
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_OBSOLETE46`

```
  case CURLE_OBSOLETE44:
  case CURLE_OBSOLETE46:
  case CURLE_OBSOLETE50:
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_OBSOLETE50`

```
  case CURLE_OBSOLETE46:
  case CURLE_OBSOLETE50:
  case CURLE_OBSOLETE51:
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_OBSOLETE51`

```
  case CURLE_OBSOLETE50:
  case CURLE_OBSOLETE51:
  case CURLE_OBSOLETE57:
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_OBSOLETE57`

```
  case CURLE_OBSOLETE51:
  case CURLE_OBSOLETE57:
  case CURLE_OBSOLETE62:
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_OBSOLETE62`

```
  case CURLE_OBSOLETE57:
  case CURLE_OBSOLETE62:
  case CURLE_OBSOLETE75:
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_OBSOLETE75`

```
  case CURLE_OBSOLETE62:
  case CURLE_OBSOLETE75:
  case CURLE_OBSOLETE76:
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_OBSOLETE76`

```
  case CURLE_OBSOLETE75:
  case CURLE_OBSOLETE76:
  case CURL_LAST:
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_OK`

```
  switch(error) {
  case CURLE_OK:
    return "No error";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```

  case CURLE_OPERATION_TIMEDOUT:
    return "Timeout was reached";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```

  case CURLE_OUT_OF_MEMORY:
    return "Out of memory";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_PARTIAL_FILE`

```

  case CURLE_PARTIAL_FILE:
    return "Transferred a partial file";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```

  case CURLE_PEER_FAILED_VERIFICATION:
    return "SSL peer certificate or SSH remote key was not OK";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_PROXY`

```

  case CURLE_PROXY:
    return "proxy handshake error";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_QUIC_CONNECT_ERROR`

```

  case CURLE_QUIC_CONNECT_ERROR:
    return "QUIC connection error";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_QUOTE_ERROR`

```

  case CURLE_QUOTE_ERROR:
    return "Quote command returned error";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_RANGE_ERROR`

```

  case CURLE_RANGE_ERROR:
    return "Requested range was not delivered by the server";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_READ_ERROR`

```

  case CURLE_READ_ERROR:
    return "Failed to open/read local data from file/application";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_RECURSIVE_API_CALL`

```

  case CURLE_RECURSIVE_API_CALL:
    return "API function called from within callback";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_RECV_ERROR`

```

  case CURLE_RECV_ERROR:
    return "Failure when receiving data from the peer";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_REMOTE_ACCESS_DENIED`

```

  case CURLE_REMOTE_ACCESS_DENIED:
    return "Access denied to remote resource";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_REMOTE_DISK_FULL`

```

  case CURLE_REMOTE_DISK_FULL:
    return "Disk full or allocation exceeded";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_REMOTE_FILE_EXISTS`

```

  case CURLE_REMOTE_FILE_EXISTS:
    return "Remote file already exists";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_REMOTE_FILE_NOT_FOUND`

```

  case CURLE_REMOTE_FILE_NOT_FOUND:
    return "Remote file not found";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_RTSP_CSEQ_ERROR`

```

  case CURLE_RTSP_CSEQ_ERROR:
    return "RTSP CSeq mismatch or invalid CSeq";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_RTSP_SESSION_ERROR`

```

  case CURLE_RTSP_SESSION_ERROR:
    return "RTSP session error";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SEND_ERROR`

```

  case CURLE_SEND_ERROR:
    return "Failed sending data to the peer";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SEND_FAIL_REWIND`

```

  case CURLE_SEND_FAIL_REWIND:
    return "Send failed since rewinding of the data stream failed";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SETOPT_OPTION_SYNTAX`

```

  case CURLE_SETOPT_OPTION_SYNTAX:
    return "Malformed option provided in a setopt";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SSH`

```

  case CURLE_SSH:
    return "Error in the SSH layer";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SSL_CACERT_BADFILE`

```

  case CURLE_SSL_CACERT_BADFILE:
    return "Problem with the SSL CA cert (path? access rights?)";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SSL_CERTPROBLEM`

```

  case CURLE_SSL_CERTPROBLEM:
    return "Problem with the local SSL certificate";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SSL_CIPHER`

```

  case CURLE_SSL_CIPHER:
    return "Could not use specified SSL cipher";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SSL_CLIENTCERT`

```

  case CURLE_SSL_CLIENTCERT:
    return "SSL Client Certificate required";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SSL_CONNECT_ERROR`

```

  case CURLE_SSL_CONNECT_ERROR:
    return "SSL connect error";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SSL_CRL_BADFILE`

```

  case CURLE_SSL_CRL_BADFILE:
    return "Failed to load CRL file (path? access rights?, format?)";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SSL_ENGINE_INITFAILED`

```

  case CURLE_SSL_ENGINE_INITFAILED:
    return "Failed to initialise SSL crypto engine";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SSL_ENGINE_NOTFOUND`

```

  case CURLE_SSL_ENGINE_NOTFOUND:
    return "SSL crypto engine not found";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SSL_ENGINE_SETFAILED`

```

  case CURLE_SSL_ENGINE_SETFAILED:
    return "Can not set SSL crypto engine as default";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SSL_INVALIDCERTSTATUS`

```

  case CURLE_SSL_INVALIDCERTSTATUS:
    return "SSL server certificate status verification FAILED";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SSL_ISSUER_ERROR`

```

  case CURLE_SSL_ISSUER_ERROR:
    return "Issuer check against peer certificate failed";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SSL_PINNEDPUBKEYNOTMATCH`

```

  case CURLE_SSL_PINNEDPUBKEYNOTMATCH:
    return "SSL public key does not match pinned public key";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_SSL_SHUTDOWN_FAILED`

```

  case CURLE_SSL_SHUTDOWN_FAILED:
    return "Failed to shut down the SSL connection";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_TFTP_ILLEGAL`

```

  case CURLE_TFTP_ILLEGAL:
    return "TFTP: Illegal operation";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_TFTP_NOSUCHUSER`

```

  case CURLE_TFTP_NOSUCHUSER:
    return "TFTP: No such user";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_TFTP_NOTFOUND`

```

  case CURLE_TFTP_NOTFOUND:
    return "TFTP: File Not Found";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_TFTP_PERM`

```

  case CURLE_TFTP_PERM:
    return "TFTP: Access Violation";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_TFTP_UNKNOWNID`

```

  case CURLE_TFTP_UNKNOWNID:
    return "TFTP: Unknown transfer ID";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_TOO_LARGE`

```

  case CURLE_TOO_LARGE:
    return "A value or data field grew larger than allowed";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_TOO_MANY_REDIRECTS`

```

  case CURLE_TOO_MANY_REDIRECTS:
    return "Number of redirects hit maximum amount";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```

  case CURLE_UNKNOWN_OPTION:
    return "An unknown option was passed in to libcurl";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_UNRECOVERABLE_POLL`

```

  case CURLE_UNRECOVERABLE_POLL:
    return "Unrecoverable error in select/poll";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_UNSUPPORTED_PROTOCOL`

```

  case CURLE_UNSUPPORTED_PROTOCOL:
    return "Unsupported protocol";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_UPLOAD_FAILED`

```

  case CURLE_UPLOAD_FAILED:
    return "Upload failed (at start/before it took off)";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_URL_MALFORMAT`

```

  case CURLE_URL_MALFORMAT:
    return "URL using bad/illegal format or missing URL";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_USE_SSL_FAILED`

```

  case CURLE_USE_SSL_FAILED:
    return "Requested SSL level failed";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```

  case CURLE_WEIRD_SERVER_REPLY:
    return "Weird server reply";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLE_WRITE_ERROR`

```

  case CURLE_WRITE_ERROR:
    return "Failed writing received data to disk/application";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLM_ABORTED_BY_CALLBACK`

```

  case CURLM_ABORTED_BY_CALLBACK:
    return "Operation was aborted by an application callback";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLM_ADDED_ALREADY`

```

  case CURLM_ADDED_ALREADY:
    return "The easy handle is already added to a multi handle";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLM_BAD_EASY_HANDLE`

```

  case CURLM_BAD_EASY_HANDLE:
    return "Invalid easy handle";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLM_BAD_FUNCTION_ARGUMENT`

```

  case CURLM_BAD_FUNCTION_ARGUMENT:
    return "A libcurl function was given a bad argument";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLM_BAD_HANDLE`

```

  case CURLM_BAD_HANDLE:
    return "Invalid multi handle";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLM_BAD_SOCKET`

```

  case CURLM_BAD_SOCKET:
    return "Invalid socket argument";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLM_CALL_MULTI_PERFORM`

```
  switch(error) {
  case CURLM_CALL_MULTI_PERFORM:
    return "Please call curl_multi_perform() soon";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLM_INTERNAL_ERROR`

```

  case CURLM_INTERNAL_ERROR:
    return "Internal error";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLM_LAST`

```

  case CURLM_LAST:
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLM_OK`

```

  case CURLM_OK:
    return "No error";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLM_OUT_OF_MEMORY`

```

  case CURLM_OUT_OF_MEMORY:
    return "Out of memory";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLM_RECURSIVE_API_CALL`

```

  case CURLM_RECURSIVE_API_CALL:
    return "API function called from within callback";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLM_UNKNOWN_OPTION`

```

  case CURLM_UNKNOWN_OPTION:
    return "Unknown option";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLM_UNRECOVERABLE_POLL`

```

  case CURLM_UNRECOVERABLE_POLL:
    return "Unrecoverable error in select/poll";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLM_WAKEUP_FAILURE`

```

  case CURLM_WAKEUP_FAILURE:
    return "Wakeup is unavailable or failed";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLMcode`

```
const char *
curl_multi_strerror(CURLMcode error)
{
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLSHE_BAD_OPTION`

```

  case CURLSHE_BAD_OPTION:
    return "Unknown share option";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLSHE_INVALID`

```

  case CURLSHE_INVALID:
    return "Invalid share handle";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLSHE_IN_USE`

```

  case CURLSHE_IN_USE:
    return "Share currently in use";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLSHE_LAST`

```

  case CURLSHE_LAST:
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLSHE_NOMEM`

```

  case CURLSHE_NOMEM:
    return "Out of memory";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLSHE_NOT_BUILT_IN`

```

  case CURLSHE_NOT_BUILT_IN:
    return "Feature not enabled in this library";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLSHE_OK`

```
  switch(error) {
  case CURLSHE_OK:
    return "No error";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLSHcode`

```
const char *
curl_share_strerror(CURLSHcode error)
{
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLU`

```
const char *
curl_url_strerror(CURLUcode error)
{
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_BAD_FILE_URL`

```

  case CURLUE_BAD_FILE_URL:
    return "Bad file:// URL";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_BAD_FRAGMENT`

```

  case CURLUE_BAD_FRAGMENT:
    return "Bad fragment";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_BAD_HANDLE`

```

  case CURLUE_BAD_HANDLE:
    return "An invalid CURLU pointer was passed as argument";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_BAD_HOSTNAME`

```

  case CURLUE_BAD_HOSTNAME:
    return "Bad hostname";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_BAD_IPV6`

```

  case CURLUE_BAD_IPV6:
    return "Bad IPv6 address";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_BAD_LOGIN`

```

  case CURLUE_BAD_LOGIN:
    return "Bad login part";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_BAD_PARTPOINTER`

```

  case CURLUE_BAD_PARTPOINTER:
    return "An invalid 'part' argument was passed as argument";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_BAD_PASSWORD`

```

  case CURLUE_BAD_PASSWORD:
    return "Bad password";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_BAD_PATH`

```

  case CURLUE_BAD_PATH:
    return "Bad path";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_BAD_PORT_NUMBER`

```

  case CURLUE_BAD_PORT_NUMBER:
    return "Port number was not a decimal number between 0 and 65535";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_BAD_QUERY`

```

  case CURLUE_BAD_QUERY:
    return "Bad query";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_BAD_SCHEME`

```

  case CURLUE_BAD_SCHEME:
    return "Bad scheme";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_BAD_SLASHES`

```

  case CURLUE_BAD_SLASHES:
    return "Unsupported number of slashes following scheme";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_BAD_USER`

```

  case CURLUE_BAD_USER:
    return "Bad user";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_LACKS_IDN`

```

  case CURLUE_LACKS_IDN:
    return "libcurl lacks IDN support";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_LAST`

```

  case CURLUE_LAST:
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_MALFORMED_INPUT`

```

  case CURLUE_MALFORMED_INPUT:
    return "Malformed input to a URL function";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_NO_FRAGMENT`

```

  case CURLUE_NO_FRAGMENT:
    return "No fragment part in the URL";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_NO_HOST`

```

  case CURLUE_NO_HOST:
    return "No host part in the URL";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_NO_OPTIONS`

```

  case CURLUE_NO_OPTIONS:
    return "No options part in the URL";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_NO_PASSWORD`

```

  case CURLUE_NO_PASSWORD:
    return "No password part in the URL";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_NO_PORT`

```

  case CURLUE_NO_PORT:
    return "No port part in the URL";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_NO_QUERY`

```

  case CURLUE_NO_QUERY:
    return "No query part in the URL";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_NO_SCHEME`

```

  case CURLUE_NO_SCHEME:
    return "No scheme part in the URL";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_NO_USER`

```

  case CURLUE_NO_USER:
    return "No user part in the URL";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_NO_ZONEID`

```

  case CURLUE_NO_ZONEID:
    return "No zoneid part in the URL";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_OK`

```
  switch(error) {
  case CURLUE_OK:
    return "No error";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_OUT_OF_MEMORY`

```

  case CURLUE_OUT_OF_MEMORY:
    return "A memory function failed";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_TOO_LARGE`

```

  case CURLUE_TOO_LARGE:
    return "A value or data field is larger than allowed";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_UNKNOWN_PART`

```

  case CURLUE_UNKNOWN_PART:
    return "An unknown part ID was passed to a URL API function";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_UNSUPPORTED_SCHEME`

```

  case CURLUE_UNSUPPORTED_SCHEME:
    return "Unsupported URL scheme";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_URLDECODE`

```

  case CURLUE_URLDECODE:
    return "URL decode error, most likely because of rubbish in the input";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUE_USER_NOT_ALLOWED`

```

  case CURLUE_USER_NOT_ALLOWED:
    return "Credentials was passed in the URL when prohibited";
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLUcode`

```
const char *
curl_url_strerror(CURLUcode error)
{
```

[↑ Back to docs](strerror_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
{
#ifndef CURL_DISABLE_VERBOSE_STRINGS
  switch(error) {
```

[↑ Back to docs](strerror_c_docs.md)

### `CURL_LAST`

```
  case CURLE_OBSOLETE76:
  case CURL_LAST:
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `CURLcode`

```
const char *
curl_easy_strerror(CURLcode error)
{
```

[↑ Back to docs](strerror_c_docs.md)

### `Call`

```
  case WSAEINTR:
    p = "Call interrupted";
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `Can`

```
  case CURLE_SSL_ENGINE_SETFAILED:
    return "Can not set SSL crypto engine as default";

```

[↑ Back to docs](strerror_c_docs.md)

### `Certificate`

```
  case CURLE_SSL_CLIENTCERT:
    return "SSL Client Certificate required";

```

[↑ Back to docs](strerror_c_docs.md)

### `Chunk`

```
  case CURLE_CHUNK_FAILED:
    return "Chunk callback failed";

```

[↑ Back to docs](strerror_c_docs.md)

### `Client`

```
  case CURLE_SSL_CLIENTCERT:
    return "SSL Client Certificate required";

```

[↑ Back to docs](strerror_c_docs.md)

### `Connection`

```
  case WSAECONNABORTED:
    p = "Connection was aborted";
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `Content`

```
  case CURLE_BAD_CONTENT_ENCODING:
    return "Unrecognized or bad HTTP Content or Transfer-Encoding";

```

[↑ Back to docs](strerror_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strerror_c_docs.md)

### `Could`

```
  case CURLE_COULDNT_RESOLVE_PROXY:
    return "Could not resolve proxy name";

```

[↑ Back to docs](strerror_c_docs.md)

### `Credentials`

```
  case CURLUE_USER_NOT_ALLOWED:
    return "Credentials was passed in the URL when prohibited";

```

[↑ Back to docs](strerror_c_docs.md)

### `Curl_sspi_strerror`

```
 * It may be more correct to call one of the variant functions instead:
 * Call Curl_sspi_strerror if the error code is definitely Windows SSPI.
 * Ca...
```

[↑ Back to docs](strerror_c_docs.md)

### `Curl_strerror`

```
#ifdef USE_WINSOCK
/* This is a helper function for Curl_strerror that converts Winsock error
 * codes (WSAGetLastError) to error messages.
```

[↑ Back to docs](strerror_c_docs.md)

### `Curl_winapi_strerror`

```
 * Call Curl_sspi_strerror if the error code is definitely Windows SSPI.
 * Call Curl_winapi_strerror if the error code is definitely Windows API.
 */
```

[↑ Back to docs](strerror_c_docs.md)


## D

### `DEBUGASSERT`

```
#ifndef _WIN32
  DEBUGASSERT(err >= 0);
#endif
```

[↑ Back to docs](strerror_c_docs.md)

### `DWORD`

```
  if(FormatMessageW((FORMAT_MESSAGE_FROM_SYSTEM |
                     FORMAT_MESSAGE_IGNORE_INSERTS), NULL, (DWORD)err,
                    LANG_NEUT...
```

[↑ Back to docs](strerror_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strerror_c_docs.md)

### `Descriptor`

```
  case WSAENOTSOCK:
    p = "Descriptor is not a socket";
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `Disconnected`

```
  case WSAEDISCON:
    p = "Disconnected";
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `Disk`

```
  case CURLE_REMOTE_DISK_FULL:
    return "Disk full or allocation exceeded";

```

[↑ Back to docs](strerror_c_docs.md)


## E

### `ECH`

```

  case CURLE_ECH_REQUIRED:
    return "ECH attempted but failed";
```

[↑ Back to docs](strerror_c_docs.md)

### `EINVAL`

```
    break;
  case WSAEINVAL:
    p = "Invalid arguments";
```

[↑ Back to docs](strerror_c_docs.md)

### `ERANGE`

```
 /*
  * The POSIX-style strerror_r() may set errno to ERANGE if insufficient
  * storage is supplied via 'strerrbuf' and 'buflen' to hold the generate...
```

[↑ Back to docs](strerror_c_docs.md)

### `ERROR_SUCCESS`

```
  {
    const char *txt = (err == ERROR_SUCCESS) ? "No error" : "Error";
    if(strlen(txt) < buflen)
```

[↑ Back to docs](strerror_c_docs.md)

### `Encoding`

```
  case CURLE_BAD_CONTENT_ENCODING:
    return "Unrecognized or bad HTTP Content or Transfer-Encoding";

```

[↑ Back to docs](strerror_c_docs.md)

### `Error`

```
  case CURLE_HTTP2:
    return "Error in the HTTP2 framing layer";

```

[↑ Back to docs](strerror_c_docs.md)

### `Extended`

```
#endif
    /* Extended Winsock errors */
  case WSASYSNOTREADY:
```

[↑ Back to docs](strerror_c_docs.md)


## F

### `FAILED`

```

  case CURLE_FAILED_INIT:
    return "Failed initialization";
```

[↑ Back to docs](strerror_c_docs.md)

### `FORMAT_MESSAGE_FROM_SYSTEM`

```
     FormatMessageW -> wcstombs is used for Windows CE compatibility. */
  if(FormatMessageW((FORMAT_MESSAGE_FROM_SYSTEM |
                     FORMAT...
```

[↑ Back to docs](strerror_c_docs.md)

### `FORMAT_MESSAGE_IGNORE_INSERTS`

```
  if(FormatMessageW((FORMAT_MESSAGE_FROM_SYSTEM |
                     FORMAT_MESSAGE_IGNORE_INSERTS), NULL, (DWORD)err,
                    LANG_NEUT...
```

[↑ Back to docs](strerror_c_docs.md)

### `FORMERR`

```

    /* Non recoverable errors, FORMERR, REFUSED, NOTIMP */
  case WSANO_RECOVERY:
```

[↑ Back to docs](strerror_c_docs.md)

### `FTP`

```

  case CURLE_FTP_ACCEPT_FAILED:
    return "FTP: The server failed to connect to data port";
```

[↑ Back to docs](strerror_c_docs.md)

### `Failed`

```
  case CURLE_FAILED_INIT:
    return "Failed initialization";

```

[↑ Back to docs](strerror_c_docs.md)

### `Failure`

```
  case CURLE_RECV_ERROR:
    return "Failure when receiving data from the peer";

```

[↑ Back to docs](strerror_c_docs.md)

### `Feature`

```
  case CURLSHE_NOT_BUILT_IN:
    return "Feature not enabled in this library";

```

[↑ Back to docs](strerror_c_docs.md)

### `File`

```
  case CURLE_TFTP_NOTFOUND:
    return "TFTP: File Not Found";

```

[↑ Back to docs](strerror_c_docs.md)

### `FormatMessageW`

```
     expect the local codepage (eg fprintf, failf, infof).
     FormatMessageW -> wcstombs is used for Windows CE compatibility. */
  if(FormatMessage...
```

[↑ Back to docs](strerror_c_docs.md)

### `Found`

```
  case CURLE_TFTP_NOTFOUND:
    return "TFTP: File Not Found";

```

[↑ Back to docs](strerror_c_docs.md)


## G

### `GetLastError`

```
/* This is a helper function for Curl_strerror that converts Winsock error
 * codes (WSAGetLastError) to error messages.
 * Returns NULL if no error m...
```

[↑ Back to docs](strerror_c_docs.md)


## H

### `HAVE_GLIBC_STRERROR_R`

```
#  if (!defined(HAVE_POSIX_STRERROR_R) && \
       !defined(HAVE_GLIBC_STRERROR_R)) || \
      (defined(HAVE_POSIX_STRERROR_R) && defined(HAVE_GLIBC_S...
```

[↑ Back to docs](strerror_c_docs.md)

### `HAVE_POSIX_STRERROR_R`

```
#ifdef HAVE_STRERROR_R
#  if (!defined(HAVE_POSIX_STRERROR_R) && \
       !defined(HAVE_GLIBC_STRERROR_R)) || \
```

[↑ Back to docs](strerror_c_docs.md)

### `HAVE_STRERROR_R`

```

#ifdef HAVE_STRERROR_R
#  if (!defined(HAVE_POSIX_STRERROR_R) && \
```

[↑ Back to docs](strerror_c_docs.md)

### `HTTP`

```

  case CURLE_HTTP2:
    return "Error in the HTTP2 framing layer";
```

[↑ Back to docs](strerror_c_docs.md)

### `HTTP2`

```

  case CURLE_HTTP2:
    return "Error in the HTTP2 framing layer";
```

[↑ Back to docs](strerror_c_docs.md)

### `Host`

```
  case WSAEHOSTDOWN:
    p = "Host down";
    break;
```

[↑ Back to docs](strerror_c_docs.md)


## I

### `IDN`

```

#ifdef USE_LIBIDN2
#include <idn2.h>
```

[↑ Back to docs](strerror_c_docs.md)

### `IPv6`

```
  case CURLUE_BAD_IPV6:
    return "Bad IPv6 address";

```

[↑ Back to docs](strerror_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](strerror_c_docs.md)

### `Illegal`

```
  case CURLE_TFTP_ILLEGAL:
    return "TFTP: Illegal operation";

```

[↑ Back to docs](strerror_c_docs.md)

### `Internal`

```
  case CURLE_HTTP_POST_ERROR:
    return "Internal problem setting up the POST";

```

[↑ Back to docs](strerror_c_docs.md)

### `Invalid`

```
  case CURLM_BAD_HANDLE:
    return "Invalid multi handle";

```

[↑ Back to docs](strerror_c_docs.md)

### `Issuer`

```
  case CURLE_SSL_ISSUER_ERROR:
    return "Issuer check against peer certificate failed";

```

[↑ Back to docs](strerror_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](strerror_c_docs.md)


## L

### `LANG_NEUTRAL`

```
                     FORMAT_MESSAGE_IGNORE_INSERTS), NULL, (DWORD)err,
                    LANG_NEUTRAL, wbuf, sizeof(wbuf)/sizeof(wchar_t), NULL)) {
...
```

[↑ Back to docs](strerror_c_docs.md)

### `LDAP`

```

  case CURLE_LDAP_CANNOT_BIND:
    return "LDAP: cannot bind";
```

[↑ Back to docs](strerror_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](strerror_c_docs.md)

### `Login`

```
  case CURLE_LOGIN_DENIED:
    return "Login denied";

```

[↑ Back to docs](strerror_c_docs.md)

### `Loop`

```
  case WSAELOOP:
    p = "Loop??";
    break;
```

[↑ Back to docs](strerror_c_docs.md)


## M

### `MUST`

```
      (defined(HAVE_POSIX_STRERROR_R) && defined(HAVE_GLIBC_STRERROR_R))
#    error "strerror_r MUST be either POSIX, glibc style"
#  endif
```

[↑ Back to docs](strerror_c_docs.md)

### `Malformed`

```
  case CURLE_SETOPT_OPTION_SYNTAX:
    return "Malformed option provided in a setopt";

```

[↑ Back to docs](strerror_c_docs.md)

### `Maximum`

```
  case CURLE_FILESIZE_EXCEEDED:
    return "Maximum file size exceeded";

```

[↑ Back to docs](strerror_c_docs.md)

### `More`

```
              "when a fatal SSL/TLS alert is received (e.g. handshake failed)."
              " More detail may be available in the Windows System eve...
```

[↑ Back to docs](strerror_c_docs.md)

### `Most`

```
   *
   * A table would not have the same benefit. Most compilers will generate
   * code very similar to a table in any case, so there is little perf...
```

[↑ Back to docs](strerror_c_docs.md)


## N

### `NOTIMP`

```

    /* Non recoverable errors, FORMERR, REFUSED, NOTIMP */
  case WSANO_RECOVERY:
```

[↑ Back to docs](strerror_c_docs.md)

### `NULL`

```
 * codes (WSAGetLastError) to error messages.
 * Returns NULL if no error message was found for error code.
 */
```

[↑ Back to docs](strerror_c_docs.md)

### `Name`

```
  case WSAENAMETOOLONG:
    p = "Name too long";
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `Need`

```
  case WSAEDESTADDRREQ:
    p = "Need destination address";
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `Network`

```
  case WSAENETDOWN:
    p = "Network down";
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `Non`

```

    /* Non-Authoritative: Host not found, or SERVERFAIL */
  case WSATRY_AGAIN:
```

[↑ Back to docs](strerror_c_docs.md)

### `Not`

```
  case CURLE_TFTP_NOTFOUND:
    return "TFTP: File Not Found";

```

[↑ Back to docs](strerror_c_docs.md)

### `Number`

```
  case CURLE_TOO_MANY_REDIRECTS:
    return "Number of redirects hit maximum amount";

```

[↑ Back to docs](strerror_c_docs.md)


## O

### `Operation`

```
  case CURLE_ABORTED_BY_CALLBACK:
    return "Operation was aborted by an application callback";

```

[↑ Back to docs](strerror_c_docs.md)

### `Our`

```
/*
 * Our thread-safe and smart strerror() replacement.
 *
```

[↑ Back to docs](strerror_c_docs.md)

### `Out`

```
  case CURLE_OUT_OF_MEMORY:
    return "Out of memory";

```

[↑ Back to docs](strerror_c_docs.md)


## P

### `PASS`

```

  case CURLE_FTP_WEIRD_PASS_REPLY:
    return "FTP: unknown PASS reply";
```

[↑ Back to docs](strerror_c_docs.md)

### `PASV`

```

  case CURLE_FTP_WEIRD_PASV_REPLY:
    return "FTP: unknown PASV reply";
```

[↑ Back to docs](strerror_c_docs.md)

### `PORT`

```

  case CURLE_UNSUPPORTED_PROTOCOL:
    return "Unsupported protocol";
```

[↑ Back to docs](strerror_c_docs.md)

### `POSIX`

```
#ifdef HAVE_STRERROR_R
#  if (!defined(HAVE_POSIX_STRERROR_R) && \
       !defined(HAVE_GLIBC_STRERROR_R)) || \
```

[↑ Back to docs](strerror_c_docs.md)

### `POST`

```

  case CURLE_HTTP_POST_ERROR:
    return "Internal problem setting up the POST";
```

[↑ Back to docs](strerror_c_docs.md)

### `PRESERVE_WINDOWS_ERROR_CODE`

```
#if defined(_WIN32) || defined(_WIN32_WCE)
#define PRESERVE_WINDOWS_ERROR_CODE
#endif
```

[↑ Back to docs](strerror_c_docs.md)

### `PRET`

```

  case CURLE_FTP_PRET_FAILED:
    return "FTP: The server did not accept the PRET command.";
```

[↑ Back to docs](strerror_c_docs.md)

### `Please`

```
  case CURLM_CALL_MULTI_PERFORM:
    return "Please call curl_multi_perform() soon";

```

[↑ Back to docs](strerror_c_docs.md)

### `Port`

```
  case CURLUE_BAD_PORT_NUMBER:
    return "Port number was not a decimal number between 0 and 65535";

```

[↑ Back to docs](strerror_c_docs.md)

### `Problem`

```
  case CURLE_SSL_CERTPROBLEM:
    return "Problem with the local SSL certificate";

```

[↑ Back to docs](strerror_c_docs.md)

### `Process`

```
  case WSAEPROCLIM:
    p = "Process limit reached";
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](strerror_c_docs.md)

### `Protocol`

```
  case WSAENOPROTOOPT:
    p = "Protocol option is unsupported";
    break;
```

[↑ Back to docs](strerror_c_docs.md)


## Q

### `QUIC`

```

  case CURLE_QUIC_CONNECT_ERROR:
    return "QUIC connection error";
```

[↑ Back to docs](strerror_c_docs.md)

### `Quote`

```
  case CURLE_QUOTE_ERROR:
    return "Quote command returned error";

```

[↑ Back to docs](strerror_c_docs.md)


## R

### `REFUSED`

```
    break;
  case WSAECONNREFUSED:
    p = "Connection refused";
```

[↑ Back to docs](strerror_c_docs.md)

### `REST`

```

  case CURLE_FTP_COULDNT_USE_REST:
    return "FTP: command REST failed";
```

[↑ Back to docs](strerror_c_docs.md)

### `RETR`

```

  case CURLE_FTP_COULDNT_RETR_FILE:
    return "FTP: could not retrieve (RETR failed) the specified file";
```

[↑ Back to docs](strerror_c_docs.md)

### `RTSP`

```

  case CURLE_RTSP_CSEQ_ERROR:
    return "RTSP CSeq mismatch or invalid CSeq";
```

[↑ Back to docs](strerror_c_docs.md)

### `Remote`

```
  case CURLE_REMOTE_FILE_EXISTS:
    return "Remote file already exists";

```

[↑ Back to docs](strerror_c_docs.md)

### `Requested`

```
  case CURLE_RANGE_ERROR:
    return "Requested range was not delivered by the server";

```

[↑ Back to docs](strerror_c_docs.md)

### `Returns`

```
 * codes (WSAGetLastError) to error messages.
 * Returns NULL if no error message was found for error code.
 */
```

[↑ Back to docs](strerror_c_docs.md)


## S

### `SEC2TXT`

```
      break;
#define SEC2TXT(sec) case sec: txt = #sec; break
    SEC2TXT(CRYPT_E_REVOKED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_ALGORITHM_MISMATCH`

```
    SEC2TXT(CRYPT_E_NOT_IN_REVOCATION_DATABASE);
    SEC2TXT(SEC_E_ALGORITHM_MISMATCH);
    SEC2TXT(SEC_E_BAD_BINDINGS);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_BAD_BINDINGS`

```
    SEC2TXT(SEC_E_ALGORITHM_MISMATCH);
    SEC2TXT(SEC_E_BAD_BINDINGS);
    SEC2TXT(SEC_E_BAD_PKGID);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_BAD_PKGID`

```
    SEC2TXT(SEC_E_BAD_BINDINGS);
    SEC2TXT(SEC_E_BAD_PKGID);
    SEC2TXT(SEC_E_BUFFER_TOO_SMALL);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_BUFFER_TOO_SMALL`

```
    SEC2TXT(SEC_E_BAD_PKGID);
    SEC2TXT(SEC_E_BUFFER_TOO_SMALL);
    SEC2TXT(SEC_E_CANNOT_INSTALL);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_CANNOT_INSTALL`

```
    SEC2TXT(SEC_E_BUFFER_TOO_SMALL);
    SEC2TXT(SEC_E_CANNOT_INSTALL);
    SEC2TXT(SEC_E_CANNOT_PACK);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_CANNOT_PACK`

```
    SEC2TXT(SEC_E_CANNOT_INSTALL);
    SEC2TXT(SEC_E_CANNOT_PACK);
    SEC2TXT(SEC_E_CERT_EXPIRED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_CERT_EXPIRED`

```
    SEC2TXT(SEC_E_CANNOT_PACK);
    SEC2TXT(SEC_E_CERT_EXPIRED);
    SEC2TXT(SEC_E_CERT_UNKNOWN);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_CERT_UNKNOWN`

```
    SEC2TXT(SEC_E_CERT_EXPIRED);
    SEC2TXT(SEC_E_CERT_UNKNOWN);
    SEC2TXT(SEC_E_CERT_WRONG_USAGE);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_CERT_WRONG_USAGE`

```
    SEC2TXT(SEC_E_CERT_UNKNOWN);
    SEC2TXT(SEC_E_CERT_WRONG_USAGE);
    SEC2TXT(SEC_E_CONTEXT_EXPIRED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_CONTEXT_EXPIRED`

```
    SEC2TXT(SEC_E_CERT_WRONG_USAGE);
    SEC2TXT(SEC_E_CONTEXT_EXPIRED);
    SEC2TXT(SEC_E_CROSSREALM_DELEGATION_FAILURE);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_CROSSREALM_DELEGATION_FAILURE`

```
    SEC2TXT(SEC_E_CONTEXT_EXPIRED);
    SEC2TXT(SEC_E_CROSSREALM_DELEGATION_FAILURE);
    SEC2TXT(SEC_E_CRYPTO_SYSTEM_INVALID);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_CRYPTO_SYSTEM_INVALID`

```
    SEC2TXT(SEC_E_CROSSREALM_DELEGATION_FAILURE);
    SEC2TXT(SEC_E_CRYPTO_SYSTEM_INVALID);
    SEC2TXT(SEC_E_DECRYPT_FAILURE);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_DECRYPT_FAILURE`

```
    SEC2TXT(SEC_E_CRYPTO_SYSTEM_INVALID);
    SEC2TXT(SEC_E_DECRYPT_FAILURE);
    SEC2TXT(SEC_E_DELEGATION_POLICY);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_DELEGATION_POLICY`

```
    SEC2TXT(SEC_E_DECRYPT_FAILURE);
    SEC2TXT(SEC_E_DELEGATION_POLICY);
    SEC2TXT(SEC_E_DELEGATION_REQUIRED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_DELEGATION_REQUIRED`

```
    SEC2TXT(SEC_E_DELEGATION_POLICY);
    SEC2TXT(SEC_E_DELEGATION_REQUIRED);
    SEC2TXT(SEC_E_DOWNGRADE_DETECTED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_DOWNGRADE_DETECTED`

```
    SEC2TXT(SEC_E_DELEGATION_REQUIRED);
    SEC2TXT(SEC_E_DOWNGRADE_DETECTED);
    SEC2TXT(SEC_E_ENCRYPT_FAILURE);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_ENCRYPT_FAILURE`

```
    SEC2TXT(SEC_E_DOWNGRADE_DETECTED);
    SEC2TXT(SEC_E_ENCRYPT_FAILURE);
    SEC2TXT(SEC_E_ILLEGAL_MESSAGE);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_ILLEGAL_MESSAGE`

```
    SEC2TXT(SEC_E_ENCRYPT_FAILURE);
    SEC2TXT(SEC_E_ILLEGAL_MESSAGE);
    SEC2TXT(SEC_E_INCOMPLETE_CREDENTIALS);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_INCOMPLETE_CREDENTIALS`

```
    SEC2TXT(SEC_E_ILLEGAL_MESSAGE);
    SEC2TXT(SEC_E_INCOMPLETE_CREDENTIALS);
    SEC2TXT(SEC_E_INCOMPLETE_MESSAGE);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_INCOMPLETE_MESSAGE`

```
    SEC2TXT(SEC_E_INCOMPLETE_CREDENTIALS);
    SEC2TXT(SEC_E_INCOMPLETE_MESSAGE);
    SEC2TXT(SEC_E_INSUFFICIENT_MEMORY);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_INSUFFICIENT_MEMORY`

```
    SEC2TXT(SEC_E_INCOMPLETE_MESSAGE);
    SEC2TXT(SEC_E_INSUFFICIENT_MEMORY);
    SEC2TXT(SEC_E_INTERNAL_ERROR);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_INTERNAL_ERROR`

```
    SEC2TXT(SEC_E_INSUFFICIENT_MEMORY);
    SEC2TXT(SEC_E_INTERNAL_ERROR);
    SEC2TXT(SEC_E_INVALID_HANDLE);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_INVALID_HANDLE`

```
    SEC2TXT(SEC_E_INTERNAL_ERROR);
    SEC2TXT(SEC_E_INVALID_HANDLE);
    SEC2TXT(SEC_E_INVALID_PARAMETER);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_INVALID_PARAMETER`

```
    SEC2TXT(SEC_E_INVALID_HANDLE);
    SEC2TXT(SEC_E_INVALID_PARAMETER);
    SEC2TXT(SEC_E_INVALID_TOKEN);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_INVALID_TOKEN`

```
    SEC2TXT(SEC_E_INVALID_PARAMETER);
    SEC2TXT(SEC_E_INVALID_TOKEN);
    SEC2TXT(SEC_E_ISSUING_CA_UNTRUSTED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_ISSUING_CA_UNTRUSTED`

```
    SEC2TXT(SEC_E_INVALID_TOKEN);
    SEC2TXT(SEC_E_ISSUING_CA_UNTRUSTED);
    SEC2TXT(SEC_E_ISSUING_CA_UNTRUSTED_KDC);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_ISSUING_CA_UNTRUSTED_KDC`

```
    SEC2TXT(SEC_E_ISSUING_CA_UNTRUSTED);
    SEC2TXT(SEC_E_ISSUING_CA_UNTRUSTED_KDC);
    SEC2TXT(SEC_E_KDC_CERT_EXPIRED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_KDC_CERT_EXPIRED`

```
    SEC2TXT(SEC_E_ISSUING_CA_UNTRUSTED_KDC);
    SEC2TXT(SEC_E_KDC_CERT_EXPIRED);
    SEC2TXT(SEC_E_KDC_CERT_REVOKED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_KDC_CERT_REVOKED`

```
    SEC2TXT(SEC_E_KDC_CERT_EXPIRED);
    SEC2TXT(SEC_E_KDC_CERT_REVOKED);
    SEC2TXT(SEC_E_KDC_INVALID_REQUEST);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_KDC_INVALID_REQUEST`

```
    SEC2TXT(SEC_E_KDC_CERT_REVOKED);
    SEC2TXT(SEC_E_KDC_INVALID_REQUEST);
    SEC2TXT(SEC_E_KDC_UNABLE_TO_REFER);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_KDC_UNABLE_TO_REFER`

```
    SEC2TXT(SEC_E_KDC_INVALID_REQUEST);
    SEC2TXT(SEC_E_KDC_UNABLE_TO_REFER);
    SEC2TXT(SEC_E_KDC_UNKNOWN_ETYPE);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_KDC_UNKNOWN_ETYPE`

```
    SEC2TXT(SEC_E_KDC_UNABLE_TO_REFER);
    SEC2TXT(SEC_E_KDC_UNKNOWN_ETYPE);
    SEC2TXT(SEC_E_LOGON_DENIED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_LOGON_DENIED`

```
    SEC2TXT(SEC_E_KDC_UNKNOWN_ETYPE);
    SEC2TXT(SEC_E_LOGON_DENIED);
    SEC2TXT(SEC_E_MAX_REFERRALS_EXCEEDED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_MAX_REFERRALS_EXCEEDED`

```
    SEC2TXT(SEC_E_LOGON_DENIED);
    SEC2TXT(SEC_E_MAX_REFERRALS_EXCEEDED);
    SEC2TXT(SEC_E_MESSAGE_ALTERED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_MESSAGE_ALTERED`

```
    SEC2TXT(SEC_E_MAX_REFERRALS_EXCEEDED);
    SEC2TXT(SEC_E_MESSAGE_ALTERED);
    SEC2TXT(SEC_E_MULTIPLE_ACCOUNTS);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_MULTIPLE_ACCOUNTS`

```
    SEC2TXT(SEC_E_MESSAGE_ALTERED);
    SEC2TXT(SEC_E_MULTIPLE_ACCOUNTS);
    SEC2TXT(SEC_E_MUST_BE_KDC);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_MUST_BE_KDC`

```
    SEC2TXT(SEC_E_MULTIPLE_ACCOUNTS);
    SEC2TXT(SEC_E_MUST_BE_KDC);
    SEC2TXT(SEC_E_NOT_OWNER);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_NOT_OWNER`

```
    SEC2TXT(SEC_E_MUST_BE_KDC);
    SEC2TXT(SEC_E_NOT_OWNER);
    SEC2TXT(SEC_E_NO_AUTHENTICATING_AUTHORITY);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_NO_AUTHENTICATING_AUTHORITY`

```
    SEC2TXT(SEC_E_NOT_OWNER);
    SEC2TXT(SEC_E_NO_AUTHENTICATING_AUTHORITY);
    SEC2TXT(SEC_E_NO_CREDENTIALS);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_NO_CREDENTIALS`

```
    SEC2TXT(SEC_E_NO_AUTHENTICATING_AUTHORITY);
    SEC2TXT(SEC_E_NO_CREDENTIALS);
    SEC2TXT(SEC_E_NO_IMPERSONATION);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_NO_IMPERSONATION`

```
    SEC2TXT(SEC_E_NO_CREDENTIALS);
    SEC2TXT(SEC_E_NO_IMPERSONATION);
    SEC2TXT(SEC_E_NO_IP_ADDRESSES);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_NO_IP_ADDRESSES`

```
    SEC2TXT(SEC_E_NO_IMPERSONATION);
    SEC2TXT(SEC_E_NO_IP_ADDRESSES);
    SEC2TXT(SEC_E_NO_KERB_KEY);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_NO_KERB_KEY`

```
    SEC2TXT(SEC_E_NO_IP_ADDRESSES);
    SEC2TXT(SEC_E_NO_KERB_KEY);
    SEC2TXT(SEC_E_NO_PA_DATA);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_NO_PA_DATA`

```
    SEC2TXT(SEC_E_NO_KERB_KEY);
    SEC2TXT(SEC_E_NO_PA_DATA);
    SEC2TXT(SEC_E_NO_S4U_PROT_SUPPORT);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_NO_S4U_PROT_SUPPORT`

```
    SEC2TXT(SEC_E_NO_PA_DATA);
    SEC2TXT(SEC_E_NO_S4U_PROT_SUPPORT);
    SEC2TXT(SEC_E_NO_TGT_REPLY);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_NO_TGT_REPLY`

```
    SEC2TXT(SEC_E_NO_S4U_PROT_SUPPORT);
    SEC2TXT(SEC_E_NO_TGT_REPLY);
    SEC2TXT(SEC_E_OUT_OF_SEQUENCE);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_OK`

```
  switch(err) {
    case SEC_E_OK:
      txt = "No error";
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_OUT_OF_SEQUENCE`

```
    SEC2TXT(SEC_E_NO_TGT_REPLY);
    SEC2TXT(SEC_E_OUT_OF_SEQUENCE);
    SEC2TXT(SEC_E_PKINIT_CLIENT_FAILURE);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_PKINIT_CLIENT_FAILURE`

```
    SEC2TXT(SEC_E_OUT_OF_SEQUENCE);
    SEC2TXT(SEC_E_PKINIT_CLIENT_FAILURE);
    SEC2TXT(SEC_E_PKINIT_NAME_MISMATCH);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_PKINIT_NAME_MISMATCH`

```
    SEC2TXT(SEC_E_PKINIT_CLIENT_FAILURE);
    SEC2TXT(SEC_E_PKINIT_NAME_MISMATCH);
    SEC2TXT(SEC_E_POLICY_NLTM_ONLY);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_POLICY_NLTM_ONLY`

```
    SEC2TXT(SEC_E_PKINIT_NAME_MISMATCH);
    SEC2TXT(SEC_E_POLICY_NLTM_ONLY);
    SEC2TXT(SEC_E_QOP_NOT_SUPPORTED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_QOP_NOT_SUPPORTED`

```
    SEC2TXT(SEC_E_POLICY_NLTM_ONLY);
    SEC2TXT(SEC_E_QOP_NOT_SUPPORTED);
    SEC2TXT(SEC_E_REVOCATION_OFFLINE_C);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_REVOCATION_OFFLINE_C`

```
    SEC2TXT(SEC_E_QOP_NOT_SUPPORTED);
    SEC2TXT(SEC_E_REVOCATION_OFFLINE_C);
    SEC2TXT(SEC_E_REVOCATION_OFFLINE_KDC);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_REVOCATION_OFFLINE_KDC`

```
    SEC2TXT(SEC_E_REVOCATION_OFFLINE_C);
    SEC2TXT(SEC_E_REVOCATION_OFFLINE_KDC);
    SEC2TXT(SEC_E_SECPKG_NOT_FOUND);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_SECPKG_NOT_FOUND`

```
    SEC2TXT(SEC_E_REVOCATION_OFFLINE_KDC);
    SEC2TXT(SEC_E_SECPKG_NOT_FOUND);
    SEC2TXT(SEC_E_SECURITY_QOS_FAILED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_SECURITY_QOS_FAILED`

```
    SEC2TXT(SEC_E_SECPKG_NOT_FOUND);
    SEC2TXT(SEC_E_SECURITY_QOS_FAILED);
    SEC2TXT(SEC_E_SHUTDOWN_IN_PROGRESS);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_SHUTDOWN_IN_PROGRESS`

```
    SEC2TXT(SEC_E_SECURITY_QOS_FAILED);
    SEC2TXT(SEC_E_SHUTDOWN_IN_PROGRESS);
    SEC2TXT(SEC_E_SMARTCARD_CERT_EXPIRED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_SMARTCARD_CERT_EXPIRED`

```
    SEC2TXT(SEC_E_SHUTDOWN_IN_PROGRESS);
    SEC2TXT(SEC_E_SMARTCARD_CERT_EXPIRED);
    SEC2TXT(SEC_E_SMARTCARD_CERT_REVOKED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_SMARTCARD_CERT_REVOKED`

```
    SEC2TXT(SEC_E_SMARTCARD_CERT_EXPIRED);
    SEC2TXT(SEC_E_SMARTCARD_CERT_REVOKED);
    SEC2TXT(SEC_E_SMARTCARD_LOGON_REQUIRED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_SMARTCARD_LOGON_REQUIRED`

```
    SEC2TXT(SEC_E_SMARTCARD_CERT_REVOKED);
    SEC2TXT(SEC_E_SMARTCARD_LOGON_REQUIRED);
    SEC2TXT(SEC_E_STRONG_CRYPTO_NOT_SUPPORTED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_STRONG_CRYPTO_NOT_SUPPORTED`

```
    SEC2TXT(SEC_E_SMARTCARD_LOGON_REQUIRED);
    SEC2TXT(SEC_E_STRONG_CRYPTO_NOT_SUPPORTED);
    SEC2TXT(SEC_E_TARGET_UNKNOWN);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_TARGET_UNKNOWN`

```
    SEC2TXT(SEC_E_STRONG_CRYPTO_NOT_SUPPORTED);
    SEC2TXT(SEC_E_TARGET_UNKNOWN);
    SEC2TXT(SEC_E_TIME_SKEW);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_TIME_SKEW`

```
    SEC2TXT(SEC_E_TARGET_UNKNOWN);
    SEC2TXT(SEC_E_TIME_SKEW);
    SEC2TXT(SEC_E_TOO_MANY_PRINCIPALS);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_TOO_MANY_PRINCIPALS`

```
    SEC2TXT(SEC_E_TIME_SKEW);
    SEC2TXT(SEC_E_TOO_MANY_PRINCIPALS);
    SEC2TXT(SEC_E_UNFINISHED_CONTEXT_DELETED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_UNFINISHED_CONTEXT_DELETED`

```
    SEC2TXT(SEC_E_TOO_MANY_PRINCIPALS);
    SEC2TXT(SEC_E_UNFINISHED_CONTEXT_DELETED);
    SEC2TXT(SEC_E_UNKNOWN_CREDENTIALS);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_UNKNOWN_CREDENTIALS`

```
    SEC2TXT(SEC_E_UNFINISHED_CONTEXT_DELETED);
    SEC2TXT(SEC_E_UNKNOWN_CREDENTIALS);
    SEC2TXT(SEC_E_UNSUPPORTED_FUNCTION);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_UNSUPPORTED_FUNCTION`

```
    SEC2TXT(SEC_E_UNKNOWN_CREDENTIALS);
    SEC2TXT(SEC_E_UNSUPPORTED_FUNCTION);
    SEC2TXT(SEC_E_UNSUPPORTED_PREAUTH);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_UNSUPPORTED_PREAUTH`

```
    SEC2TXT(SEC_E_UNSUPPORTED_FUNCTION);
    SEC2TXT(SEC_E_UNSUPPORTED_PREAUTH);
    SEC2TXT(SEC_E_UNTRUSTED_ROOT);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_UNTRUSTED_ROOT`

```
    SEC2TXT(SEC_E_UNSUPPORTED_PREAUTH);
    SEC2TXT(SEC_E_UNTRUSTED_ROOT);
    SEC2TXT(SEC_E_WRONG_CREDENTIAL_HANDLE);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_WRONG_CREDENTIAL_HANDLE`

```
    SEC2TXT(SEC_E_UNTRUSTED_ROOT);
    SEC2TXT(SEC_E_WRONG_CREDENTIAL_HANDLE);
    SEC2TXT(SEC_E_WRONG_PRINCIPAL);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_E_WRONG_PRINCIPAL`

```
    SEC2TXT(SEC_E_WRONG_CREDENTIAL_HANDLE);
    SEC2TXT(SEC_E_WRONG_PRINCIPAL);
    SEC2TXT(SEC_I_COMPLETE_AND_CONTINUE);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_I_COMPLETE_AND_CONTINUE`

```
    SEC2TXT(SEC_E_WRONG_PRINCIPAL);
    SEC2TXT(SEC_I_COMPLETE_AND_CONTINUE);
    SEC2TXT(SEC_I_COMPLETE_NEEDED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_I_COMPLETE_NEEDED`

```
    SEC2TXT(SEC_I_COMPLETE_AND_CONTINUE);
    SEC2TXT(SEC_I_COMPLETE_NEEDED);
    SEC2TXT(SEC_I_CONTEXT_EXPIRED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_I_CONTEXT_EXPIRED`

```
    SEC2TXT(SEC_I_COMPLETE_NEEDED);
    SEC2TXT(SEC_I_CONTEXT_EXPIRED);
    SEC2TXT(SEC_I_CONTINUE_NEEDED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_I_CONTINUE_NEEDED`

```
    SEC2TXT(SEC_I_CONTEXT_EXPIRED);
    SEC2TXT(SEC_I_CONTINUE_NEEDED);
    SEC2TXT(SEC_I_INCOMPLETE_CREDENTIALS);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_I_INCOMPLETE_CREDENTIALS`

```
    SEC2TXT(SEC_I_CONTINUE_NEEDED);
    SEC2TXT(SEC_I_INCOMPLETE_CREDENTIALS);
    SEC2TXT(SEC_I_LOCAL_LOGON);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_I_LOCAL_LOGON`

```
    SEC2TXT(SEC_I_INCOMPLETE_CREDENTIALS);
    SEC2TXT(SEC_I_LOCAL_LOGON);
    SEC2TXT(SEC_I_NO_LSA_CONTEXT);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_I_NO_LSA_CONTEXT`

```
    SEC2TXT(SEC_I_LOCAL_LOGON);
    SEC2TXT(SEC_I_NO_LSA_CONTEXT);
    SEC2TXT(SEC_I_RENEGOTIATE);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_I_RENEGOTIATE`

```
    SEC2TXT(SEC_I_NO_LSA_CONTEXT);
    SEC2TXT(SEC_I_RENEGOTIATE);
    SEC2TXT(SEC_I_SIGNATURE_NEEDED);
```

[↑ Back to docs](strerror_c_docs.md)

### `SEC_I_SIGNATURE_NEEDED`

```
    SEC2TXT(SEC_I_RENEGOTIATE);
    SEC2TXT(SEC_I_SIGNATURE_NEEDED);
    default:
```

[↑ Back to docs](strerror_c_docs.md)

### `SERVERFAIL`

```

    /* Non-Authoritative: Host not found, or SERVERFAIL */
  case WSATRY_AGAIN:
```

[↑ Back to docs](strerror_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](strerror_c_docs.md)

### `SSH`

```
  case CURLE_PEER_FAILED_VERIFICATION:
    return "SSL peer certificate or SSH remote key was not OK";

```

[↑ Back to docs](strerror_c_docs.md)

### `SSL`

```

  case CURLE_SSL_CONNECT_ERROR:
    return "SSL connect error";
```

[↑ Back to docs](strerror_c_docs.md)

### `SSPI`

```

#ifdef USE_WINDOWS_SSPI
#include "curl_sspi.h"
```

[↑ Back to docs](strerror_c_docs.md)

### `STRERROR`

```

#ifdef HAVE_STRERROR_R
#  if (!defined(HAVE_POSIX_STRERROR_R) && \
```

[↑ Back to docs](strerror_c_docs.md)

### `SalfordC`

```
    break;
#ifdef WSAEDISCON  /* missing in SalfordC! */
  case WSAEDISCON:
```

[↑ Back to docs](strerror_c_docs.md)

### `Send`

```
  case CURLE_SEND_FAIL_REWIND:
    return "Send failed since rewinding of the data stream failed";

```

[↑ Back to docs](strerror_c_docs.md)

### `Server`

```
  case CURLE_GOT_NOTHING:
    return "Server returned nothing (no headers, no data)";

```

[↑ Back to docs](strerror_c_docs.md)

### `SetLastError`

```
  if(old_win_err != GetLastError())
    SetLastError(old_win_err);
#endif
```

[↑ Back to docs](strerror_c_docs.md)

### `Share`

```
  case CURLSHE_IN_USE:
    return "Share currently in use";

```

[↑ Back to docs](strerror_c_docs.md)

### `Socket`

```
  case CURLE_AGAIN:
    return "Socket not ready for send/recv";

```

[↑ Back to docs](strerror_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](strerror_c_docs.md)

### `Something`

```
   * code very similar to a table in any case, so there is little performance
   * gain from a table. Something is broken for the user's application,
...
```

[↑ Back to docs](strerror_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](strerror_c_docs.md)

### `Stream`

```
  case CURLE_HTTP2_STREAM:
    return "Stream error in the HTTP/2 framing layer";

```

[↑ Back to docs](strerror_c_docs.md)

### `System`

```
              "when a fatal SSL/TLS alert is received (e.g. handshake failed)."
              " More detail may be available in the Windows System eve...
```

[↑ Back to docs](strerror_c_docs.md)


## T

### `TFTP`

```

  case CURLE_TFTP_NOTFOUND:
    return "TFTP: File Not Found";
```

[↑ Back to docs](strerror_c_docs.md)

### `TLS`

```
              "SEC_E_ILLEGAL_MESSAGE (0x%08X) - This error usually occurs "
              "when a fatal SSL/TLS alert is received (e.g. handshake fail...
```

[↑ Back to docs](strerror_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](strerror_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](strerror_c_docs.md)

### `Timed`

```
  case WSAETIMEDOUT:
    p = "Timed out";
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `Timeout`

```
  case CURLE_OPERATION_TIMEDOUT:
    return "Timeout was reached";

```

[↑ Back to docs](strerror_c_docs.md)

### `Too`

```
  case WSAETOOMANYREFS:
    p = "Too many references";
    break;
```

[↑ Back to docs](strerror_c_docs.md)

### `Transfer`

```
  case CURLE_PARTIAL_FILE:
    return "Transferred a partial file";

```

[↑ Back to docs](strerror_c_docs.md)

### `Transferred`

```
  case CURLE_PARTIAL_FILE:
    return "Transferred a partial file";

```

[↑ Back to docs](strerror_c_docs.md)

### `Truncate`

```

  /* Truncate multiple lines */
  p = strchr(buf, '\n');
```

[↑ Back to docs](strerror_c_docs.md)


## U

### `URL`

```
const char *
curl_easy_strerror(CURLcode error)
{
```

[↑ Back to docs](strerror_c_docs.md)

### `USE_LIBIDN2`

```

#ifdef USE_LIBIDN2
#include <idn2.h>
```

[↑ Back to docs](strerror_c_docs.md)

### `USE_WINDOWS_SSPI`

```

#ifdef USE_WINDOWS_SSPI
#include "curl_sspi.h"
```

[↑ Back to docs](strerror_c_docs.md)

### `USE_WINSOCK`

```

#ifdef USE_WINSOCK
/* This is a helper function for Curl_strerror that converts Winsock error
```

[↑ Back to docs](strerror_c_docs.md)

### `Unable`

```
  case CURLE_FTP_BAD_FILE_LIST:
    return "Unable to parse FTP file list";

```

[↑ Back to docs](strerror_c_docs.md)

### `Unknown`

```
  case CURLE_TFTP_UNKNOWNID:
    return "TFTP: Unknown transfer ID";

```

[↑ Back to docs](strerror_c_docs.md)

### `Unrecognized`

```
  case CURLE_BAD_CONTENT_ENCODING:
    return "Unrecognized or bad HTTP Content or Transfer-Encoding";

```

[↑ Back to docs](strerror_c_docs.md)

### `Unrecoverable`

```
  case CURLE_UNRECOVERABLE_POLL:
    return "Unrecoverable error in select/poll";

```

[↑ Back to docs](strerror_c_docs.md)

### `Unsupported`

```
  case CURLE_UNSUPPORTED_PROTOCOL:
    return "Unsupported protocol";

```

[↑ Back to docs](strerror_c_docs.md)

### `Upload`

```
  case CURLE_UPLOAD_FAILED:
    return "Upload failed (at start/before it took off)";

```

[↑ Back to docs](strerror_c_docs.md)


## V

### `Valid`

```

    /* Valid name, no data record of requested type */
  case WSANO_DATA:
```

[↑ Back to docs](strerror_c_docs.md)

### `Variant`

```
 * Curl_winapi_strerror:
 * Variant of Curl_strerror if the error code is definitely Windows API.
 */
```

[↑ Back to docs](strerror_c_docs.md)

### `Violation`

```
  case CURLE_TFTP_PERM:
    return "TFTP: Access Violation";

```

[↑ Back to docs](strerror_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strerror_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEACCES`

```
    break;
  case WSAEACCES:
    p = "Bad access";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEADDRINUSE`

```
    break;
  case WSAEADDRINUSE:
    p = "Address already in use";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEADDRNOTAVAIL`

```
    break;
  case WSAEADDRNOTAVAIL:
    p = "Address not available";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEAFNOSUPPORT`

```
    break;
  case WSAEAFNOSUPPORT:
    p = "Address family not supported";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEALREADY`

```
  case WSAEINPROGRESS:
  case WSAEALREADY:
    p = "Blocking call in progress";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEBADF`

```
    break;
  case WSAEBADF:
    p = "Bad file";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAECONNABORTED`

```
    break;
  case WSAECONNABORTED:
    p = "Connection was aborted";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAECONNREFUSED`

```
    break;
  case WSAECONNREFUSED:
    p = "Connection refused";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAECONNRESET`

```
    break;
  case WSAECONNRESET:
    p = "Connection was reset";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEDESTADDRREQ`

```
    break;
  case WSAEDESTADDRREQ:
    p = "Need destination address";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEDISCON`

```
    break;
#ifdef WSAEDISCON  /* missing in SalfordC! */
  case WSAEDISCON:
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEDQUOT`

```
    break;
  case WSAEDQUOT:
    p = "Bad quota";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEFAULT`

```
    break;
  case WSAEFAULT:
    p = "Bad argument";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEHOSTDOWN`

```
    break;
  case WSAEHOSTDOWN:
    p = "Host down";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEHOSTUNREACH`

```
    break;
  case WSAEHOSTUNREACH:
    p = "Host unreachable";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEINPROGRESS`

```
    break;
  case WSAEINPROGRESS:
  case WSAEALREADY:
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEINTR`

```
  switch(err) {
  case WSAEINTR:
    p = "Call interrupted";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEINVAL`

```
    break;
  case WSAEINVAL:
    p = "Invalid arguments";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEISCONN`

```
    break;
  case WSAEISCONN:
    p = "Socket is already connected";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAELOOP`

```
    break;
  case WSAELOOP:
    p = "Loop??";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEMFILE`

```
    break;
  case WSAEMFILE:
    p = "Out of file descriptors";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEMSGSIZE`

```
    break;
  case WSAEMSGSIZE:
    p = "Bad message size";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAENAMETOOLONG`

```
    break;
  case WSAENAMETOOLONG:
    p = "Name too long";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAENETDOWN`

```
    break;
  case WSAENETDOWN:
    p = "Network down";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAENETRESET`

```
    break;
  case WSAENETRESET:
    p = "Network has been reset";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAENETUNREACH`

```
    break;
  case WSAENETUNREACH:
    p = "Network unreachable";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAENOBUFS`

```
    break;
  case WSAENOBUFS:
    p = "No buffer space";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAENOPROTOOPT`

```
    break;
  case WSAENOPROTOOPT:
    p = "Protocol option is unsupported";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAENOTCONN`

```
    break;
  case WSAENOTCONN:
    p = "Socket is not connected";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAENOTEMPTY`

```
    break;
  case WSAENOTEMPTY:
    p = "Not empty";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAENOTSOCK`

```
    break;
  case WSAENOTSOCK:
    p = "Descriptor is not a socket";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEOPNOTSUPP`

```
    break;
  case WSAEOPNOTSUPP:
    p = "Operation not supported";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEPFNOSUPPORT`

```
    break;
  case WSAEPFNOSUPPORT:
    p = "Protocol family not supported";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEPROCLIM`

```
    break;
  case WSAEPROCLIM:
    p = "Process limit reached";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEPROTONOSUPPORT`

```
    break;
  case WSAEPROTONOSUPPORT:
    p = "Protocol is unsupported";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEPROTOTYPE`

```
    break;
  case WSAEPROTOTYPE:
    p = "Bad protocol";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEREMOTE`

```
    break;
  case WSAEREMOTE:
    p = "Remote error";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAESHUTDOWN`

```
    break;
  case WSAESHUTDOWN:
    p = "Socket has been shut down";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAESOCKTNOSUPPORT`

```
    break;
  case WSAESOCKTNOSUPPORT:
    p = "Socket is unsupported";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAESTALE`

```
    break;
  case WSAESTALE:
    p = "Something is stale";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAETIMEDOUT`

```
    break;
  case WSAETIMEDOUT:
    p = "Timed out";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAETOOMANYREFS`

```
    break;
  case WSAETOOMANYREFS:
    p = "Too many references";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEUSERS`

```
    break;
  case WSAEUSERS:
    p = "Too many users";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAEWOULDBLOCK`

```
    break;
  case WSAEWOULDBLOCK:
    p = "Call would block";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAGetLastError`

```
/* This is a helper function for Curl_strerror that converts Winsock error
 * codes (WSAGetLastError) to error messages.
 * Returns NULL if no error m...
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAHOST_NOT_FOUND`

```
     * Authoritative Answer: Host not found */
  case WSAHOST_NOT_FOUND:
    p = "Host not found";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSANOTINITIALISED`

```
    break;
  case WSANOTINITIALISED:
    p = "Winsock library not initialised";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSANO_DATA`

```
    /* Valid name, no data record of requested type */
  case WSANO_DATA:
    p = "No data record of requested type";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSANO_RECOVERY`

```
    /* Non recoverable errors, FORMERR, REFUSED, NOTIMP */
  case WSANO_RECOVERY:
    p = "Unrecoverable error in call to nameserver";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSASYSNOTREADY`

```
    /* Extended Winsock errors */
  case WSASYSNOTREADY:
    p = "Winsock library is not ready";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSATRY_AGAIN`

```
    /* Non-Authoritative: Host not found, or SERVERFAIL */
  case WSATRY_AGAIN:
    p = "Host not found, try again";
```

[↑ Back to docs](strerror_c_docs.md)

### `WSAVERNOTSUPPORTED`

```
    break;
  case WSAVERNOTSUPPORTED:
    p = "Winsock version not supported";
```

[↑ Back to docs](strerror_c_docs.md)

### `Wakeup`

```
  case CURLM_WAKEUP_FAILURE:
    return "Wakeup is unavailable or failed";

```

[↑ Back to docs](strerror_c_docs.md)

### `Wall`

```
  /*
   * By using a switch, gcc -Wall will complain about enum values
   * which do not appear, helping keep this function up-to-date.
```

[↑ Back to docs](strerror_c_docs.md)

### `Weird`

```
  case CURLE_WEIRD_SERVER_REPLY:
    return "Weird server reply";

```

[↑ Back to docs](strerror_c_docs.md)

### `Werror`

```
   * which do not appear, helping keep this function up-to-date.
   * By using gcc -Wall -Werror, you cannot forget.
   *
```

[↑ Back to docs](strerror_c_docs.md)

### `Windows`

```
#if defined(_WIN32) || defined(_WIN32_WCE)
/* This is a helper function for Curl_strerror that converts Windows API error
 * codes (GetLastError) to e...
```

[↑ Back to docs](strerror_c_docs.md)

### `Winsock`

```
#ifdef USE_WINSOCK
/* This is a helper function for Curl_strerror that converts Winsock error
 * codes (WSAGetLastError) to error messages.
```

[↑ Back to docs](strerror_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](strerror_c_docs.md)


## _

### `_does`

```
   * gain from a table. Something is broken for the user's application,
   * anyways, so does it matter how fast it _does not_ work?
   *
```

[↑ Back to docs](strerror_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
