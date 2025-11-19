# Keywords Index: typecheck-gcc.h

**Source:** `third_party/curl/include/curl/typecheck-gcc.h`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `about`

```
#ifdef HEADER_SSL_H
/* hack: if we included OpenSSL's ssl.h, we know about SSL_CTX
 * this will of course break if we are included before OpenSSL head...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `abuffer`

```

/* evaluates to true if expr is abuffer suitable for CURLOPT_ERRORBUFFER */
/* XXX: also check size of an char[] array? */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `accepted`

```
/* evaluates to true if expr is a long (no matter the signedness)
 * XXX: for now, int is also accepted (and therefore short and char, which
 * are pr...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `accurate`

```
/* evaluates to true if expr is NULL */
/* XXX: must not evaluate expr, so this check is not accurate */
#define curlcheck_NULL(expr)                 ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `actual`

```

/* the actual warnings, triggered by calling the _curl_easy_setopt_err*
 * functions */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `add`

```

/* To add a new kind of warning, add an
 *   if(curlcheck_sometype_option(_curl_opt))
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `affects`

```
 * NOTE: We use two nested 'if' statements here instead of the && operator, in
 *       order to work around gcc bug #32061. It affects only gcc 4.3.x...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `anything`

```
 * to the or-expression. If the option takes a long or curl_off_t, you do not
 * have to do anything
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `apply`

```
 * the actual expression passed to the curl_easy_setopt macro. This
 * means that you can only apply the sizeof and __typeof__ operators, no
 * == or ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `appropriate`

```
 * To add an option that uses the same type as an existing option, you will
 * just need to extend the appropriate _curl_*_option macro
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `arg`

```
/* wraps curl_easy_getinfo() with typechecking */
#define curl_easy_getinfo(handle, info, arg)                            \
  __extension__({         ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `argument`

```
/*
 * For now, just make sure that the functions are called with three arguments
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `arguments`

```
/*
 * For now, just make sure that the functions are called with three arguments
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `around`

```
 * NOTE: We use two nested 'if' statements here instead of the && operator, in
 *       order to work around gcc bug #32061. It affects only gcc 4.3.x...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `array`

```
/* evaluates to true if expr is abuffer suitable for CURLOPT_ERRORBUFFER */
/* XXX: also check size of an char[] array? */
#define curlcheck_error_buf...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `before`

```
/* hack: if we included OpenSSL's ssl.h, we know about SSL_CTX
 * this will of course break if we are included before OpenSSL headers...
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `below`

```
 * block and define curlcheck_sometype_option, curlcheck_sometype and
 * _curl_easy_setopt_err_sometype below
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `between`

```

/* helper: __builtin_types_compatible_p distinguishes between functions and
 * function pointers, hide it */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `block`

```
 *       _curl_easy_setopt_err_sometype();
 * block and define curlcheck_sometype_option, curlcheck_sometype and
 * _curl_easy_setopt_err_sometype bel...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `break`

```
/* hack: if we included OpenSSL's ssl.h, we know about SSL_CTX
 * this will of course break if we are included before OpenSSL headers...
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `buffer`

```
          if((_curl_opt) == CURLOPT_ERRORBUFFER)                        \
            if(!curlcheck_error_buffer(value))                          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `bug`

```
 * NOTE: We use two nested 'if' statements here instead of the && operator, in
 *       order to work around gcc bug #32061. It affects only gcc 4.3.x...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURL`

```
#ifndef CURLINC_TYPECHECK_GCC_H
#define CURLINC_TYPECHECK_GCC_H
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLINC_TYPECHECK_GCC_H`

```
#ifndef CURLINC_TYPECHECK_GCC_H
#define CURLINC_TYPECHECK_GCC_H
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLINFO`

```
  __extension__({                                                       \
      CURLINFO _curl_info = (info);                                     \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLINFO_CERTINFO`

```
/* true if info expects a pointer to struct curl_certinfo * argument */
#define curlcheck_certinfo_info(info) ((info) == CURLINFO_CERTINFO)

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLINFO_COOKIELIST`

```
#define curlcheck_slist_info(info)                                      \
  (((info) == CURLINFO_SSL_ENGINES) || ((info) == CURLINFO_COOKIELIST))

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLINFO_DOUBLE`

```
#define curlcheck_long_info(info)                       \
  (CURLINFO_LONG < (info) && (info) < CURLINFO_DOUBLE)

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLINFO_LONG`

```
#define curlcheck_string_info(info)                             \
  (CURLINFO_STRING < (info) && (info) < CURLINFO_LONG &&        \
   (info) != CURLI...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLINFO_OFF_T`

```
#define curlcheck_socket_info(info)                     \
  (CURLINFO_SOCKET < (info) && (info) < CURLINFO_OFF_T)

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLINFO_PRIVATE`

```
  (CURLINFO_STRING < (info) && (info) < CURLINFO_LONG &&        \
   (info) != CURLINFO_PRIVATE)

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLINFO_SLIST`

```
#define curlcheck_double_info(info)                     \
  (CURLINFO_DOUBLE < (info) && (info) < CURLINFO_SLIST)

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLINFO_SOCKET`

```
#define curlcheck_socket_info(info)                     \
  (CURLINFO_SOCKET < (info) && (info) < CURLINFO_OFF_T)

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLINFO_SSL_ENGINES`

```
#define curlcheck_slist_info(info)                                      \
  (((info) == CURLINFO_SSL_ENGINES) || ((info) == CURLINFO_COOKIELIST))

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLINFO_STRING`

```
#define curlcheck_string_info(info)                             \
  (CURLINFO_STRING < (info) && (info) < CURLINFO_LONG &&        \
   (info) != CURLI...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLINFO_TLS_SESSION`

```
#define curlcheck_tlssessioninfo_info(info)                              \
  (((info) == CURLINFO_TLS_SSL_PTR) || ((info) == CURLINFO_TLS_SESSION))

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLINFO_TLS_SSL_PTR`

```
#define curlcheck_tlssessioninfo_info(info)                              \
  (((info) == CURLINFO_TLS_SSL_PTR) || ((info) == CURLINFO_TLS_SESSION))

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPTTYPE_BLOB`

```
#define curlcheck_off_t_option(option)          \
  (((option) > CURLOPTTYPE_OFF_T) && ((option) < CURLOPTTYPE_BLOB))

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPTTYPE_OBJECTPOINT`

```
#define curlcheck_long_option(option)                   \
  (0 < (option) && (option) < CURLOPTTYPE_OBJECTPOINT)

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPTTYPE_OFF_T`

```
#define curlcheck_off_t_option(option)          \
  (((option) > CURLOPTTYPE_OFF_T) && ((option) < CURLOPTTYPE_BLOB))

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_ABSTRACT_UNIX_SOCKET`

```
#define curlcheck_string_option(option)                                       \
  ((option) == CURLOPT_ABSTRACT_UNIX_SOCKET ||                        ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_ACCEPT_ENCODING`

```
  ((option) == CURLOPT_ABSTRACT_UNIX_SOCKET ||                                \
   (option) == CURLOPT_ACCEPT_ENCODING ||                             ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_ALTSVC`

```
   (option) == CURLOPT_ACCEPT_ENCODING ||                                     \
   (option) == CURLOPT_ALTSVC ||                                      ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_AWS_SIGV4`

```
   (option) == CURLOPT_USERNAME ||                                            \
   (option) == CURLOPT_AWS_SIGV4 ||                                   ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_CAINFO`

```
   (option) == CURLOPT_ALTSVC ||                                              \
   (option) == CURLOPT_CAINFO ||                                      ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_CAPATH`

```
   (option) == CURLOPT_CAINFO ||                                              \
   (option) == CURLOPT_CAPATH ||                                      ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_CHUNK_DATA`

```
#define curlcheck_cb_data_option(option)                                      \
  ((option) == CURLOPT_CHUNK_DATA ||                                  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_CLOSESOCKETDATA`

```
  ((option) == CURLOPT_CHUNK_DATA ||                                          \
   (option) == CURLOPT_CLOSESOCKETDATA ||                             ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_CONNECT_TO`

```
   (option) == CURLOPT_TELNETOPTIONS ||                                       \
   (option) == CURLOPT_CONNECT_TO ||                                  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_CONV_FROM_NETWORK_FUNCTION`

```
  ((option) == CURLOPT_CONV_TO_NETWORK_FUNCTION ||                      \
   (option) == CURLOPT_CONV_FROM_NETWORK_FUNCTION ||                    \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_CONV_FROM_UTF8_FUNCTION`

```
   (option) == CURLOPT_CONV_FROM_NETWORK_FUNCTION ||                    \
   (option) == CURLOPT_CONV_FROM_UTF8_FUNCTION)

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_CONV_TO_NETWORK_FUNCTION`

```
#define curlcheck_conv_cb_option(option)                                \
  ((option) == CURLOPT_CONV_TO_NETWORK_FUNCTION ||                      \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_COOKIE`

```
   (option) == CURLOPT_CAPATH ||                                              \
   (option) == CURLOPT_COOKIE ||                                      ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_COOKIEFILE`

```
   (option) == CURLOPT_COOKIE ||                                              \
   (option) == CURLOPT_COOKIEFILE ||                                  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_COOKIEJAR`

```
   (option) == CURLOPT_COOKIEFILE ||                                          \
   (option) == CURLOPT_COOKIEJAR ||                                   ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_COOKIELIST`

```
   (option) == CURLOPT_COOKIEJAR ||                                           \
   (option) == CURLOPT_COOKIELIST ||                                  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_COPYPOSTFIELDS`

```
  ((option) == CURLOPT_POSTFIELDS ||                                          \
   (option) == CURLOPT_COPYPOSTFIELDS ||                              ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_CRLFILE`

```
   (option) == CURLOPT_COOKIELIST ||                                          \
   (option) == CURLOPT_CRLFILE ||                                     ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_CUSTOMREQUEST`

```
   (option) == CURLOPT_CRLFILE ||                                             \
   (option) == CURLOPT_CUSTOMREQUEST ||                               ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_DEBUGDATA`

```
   (option) == CURLOPT_CLOSESOCKETDATA ||                                     \
   (option) == CURLOPT_DEBUGDATA ||                                   ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_DEBUGFUNCTION`

```
              _curl_easy_setopt_err_progress_cb();                      \
          if((_curl_opt) == CURLOPT_DEBUGFUNCTION)                      \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_DEFAULT_PROTOCOL`

```
   (option) == CURLOPT_CUSTOMREQUEST ||                                       \
   (option) == CURLOPT_DEFAULT_PROTOCOL ||                            ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_DNS_INTERFACE`

```
   (option) == CURLOPT_DEFAULT_PROTOCOL ||                                    \
   (option) == CURLOPT_DNS_INTERFACE ||                               ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_DNS_LOCAL_IP4`

```
   (option) == CURLOPT_DNS_INTERFACE ||                                       \
   (option) == CURLOPT_DNS_LOCAL_IP4 ||                               ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_DNS_LOCAL_IP6`

```
   (option) == CURLOPT_DNS_LOCAL_IP4 ||                                       \
   (option) == CURLOPT_DNS_LOCAL_IP6 ||                               ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_DNS_SERVERS`

```
   (option) == CURLOPT_DNS_LOCAL_IP6 ||                                       \
   (option) == CURLOPT_DNS_SERVERS ||                                 ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_DOH_URL`

```
   (option) == CURLOPT_DNS_SERVERS ||                                         \
   (option) == CURLOPT_DOH_URL ||                                     ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_ECH`

```
   (option) == CURLOPT_DOH_URL ||                                             \
   (option) == CURLOPT_ECH        ||                                  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_EGDSOCKET`

```
   (option) == CURLOPT_ECH        ||                                          \
   (option) == CURLOPT_EGDSOCKET ||                                   ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_ERRORBUFFER`

```
              _curl_easy_setopt_err_cb_data();                          \
          if((_curl_opt) == CURLOPT_ERRORBUFFER)                        \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_FNMATCH_DATA`

```
   (option) == CURLOPT_DEBUGDATA ||                                           \
   (option) == CURLOPT_FNMATCH_DATA ||                                ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_FTPPORT`

```
   (option) == CURLOPT_FTP_ALTERNATIVE_TO_USER ||                             \
   (option) == CURLOPT_FTPPORT ||                                     ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_FTP_ACCOUNT`

```
   (option) == CURLOPT_EGDSOCKET ||                                           \
   (option) == CURLOPT_FTP_ACCOUNT ||                                 ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_FTP_ALTERNATIVE_TO_USER`

```
   (option) == CURLOPT_FTP_ACCOUNT ||                                         \
   (option) == CURLOPT_FTP_ALTERNATIVE_TO_USER ||                     ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_HAPROXY_CLIENT_IP`

```
   (option) == CURLOPT_HSTS ||                                                \
   (option) == CURLOPT_HAPROXY_CLIENT_IP ||                           ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_HEADERDATA`

```
   (option) == CURLOPT_FNMATCH_DATA ||                                        \
   (option) == CURLOPT_HEADERDATA ||                                  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_HEADERFUNCTION`

```
#define curlcheck_write_cb_option(option)                               \
  ((option) == CURLOPT_HEADERFUNCTION ||                                \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_HSTS`

```
   (option) == CURLOPT_FTPPORT ||                                             \
   (option) == CURLOPT_HSTS ||                                        ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_HSTSREADDATA`

```
   (option) == CURLOPT_HEADERDATA ||                                          \
   (option) == CURLOPT_HSTSREADDATA ||                                ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_HSTSWRITEDATA`

```
   (option) == CURLOPT_HSTSREADDATA ||                                        \
   (option) == CURLOPT_HSTSWRITEDATA ||                               ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_HTTP200ALIASES`

```
#define curlcheck_slist_option(option)                                        \
  ((option) == CURLOPT_HTTP200ALIASES ||                              ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_HTTPHEADER`

```
  ((option) == CURLOPT_HTTP200ALIASES ||                                      \
   (option) == CURLOPT_HTTPHEADER ||                                  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_HTTPPOST`

```
              _curl_easy_setopt_err_postfields();                       \
          if((_curl_opt) == CURLOPT_HTTPPOST)                           \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_INTERFACE`

```
   (option) == CURLOPT_HAPROXY_CLIENT_IP ||                                   \
   (option) == CURLOPT_INTERFACE ||                                   ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_INTERLEAVEDATA`

```
   (option) == CURLOPT_HSTSWRITEDATA ||                                       \
   (option) == CURLOPT_INTERLEAVEDATA ||                              ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_IOCTLDATA`

```
   (option) == CURLOPT_INTERLEAVEDATA ||                                      \
   (option) == CURLOPT_IOCTLDATA ||                                   ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_IOCTLFUNCTION`

```
              _curl_easy_setopt_err_read_cb();                          \
          if((_curl_opt) == CURLOPT_IOCTLFUNCTION)                      \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_ISSUERCERT`

```
   (option) == CURLOPT_INTERFACE ||                                           \
   (option) == CURLOPT_ISSUERCERT ||                                  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_KEYPASSWD`

```
   (option) == CURLOPT_ISSUERCERT ||                                          \
   (option) == CURLOPT_KEYPASSWD ||                                   ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_KRBLEVEL`

```
   (option) == CURLOPT_KEYPASSWD ||                                           \
   (option) == CURLOPT_KRBLEVEL ||                                    ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_LOGIN_OPTIONS`

```
   (option) == CURLOPT_KRBLEVEL ||                                            \
   (option) == CURLOPT_LOGIN_OPTIONS ||                               ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_MAIL_AUTH`

```
   (option) == CURLOPT_LOGIN_OPTIONS ||                                       \
   (option) == CURLOPT_MAIL_AUTH ||                                   ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_MAIL_FROM`

```
   (option) == CURLOPT_MAIL_AUTH ||                                           \
   (option) == CURLOPT_MAIL_FROM ||                                   ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_MAIL_RCPT`

```
   (option) == CURLOPT_HTTPHEADER ||                                          \
   (option) == CURLOPT_MAIL_RCPT ||                                   ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_MIMEPOST`

```
              _curl_easy_setopt_err_curl_httpost();                     \
          if((_curl_opt) == CURLOPT_MIMEPOST)                           \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_NETRC_FILE`

```
   (option) == CURLOPT_MAIL_FROM ||                                           \
   (option) == CURLOPT_NETRC_FILE ||                                  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_NOPROXY`

```
   (option) == CURLOPT_NETRC_FILE ||                                          \
   (option) == CURLOPT_NOPROXY ||                                     ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_OPENSOCKETDATA`

```
   (option) == CURLOPT_IOCTLDATA ||                                           \
   (option) == CURLOPT_OPENSOCKETDATA ||                              ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_OPENSOCKETFUNCTION`

```
              _curl_easy_setopt_err_sockopt_cb();                       \
          if((_curl_opt) == CURLOPT_OPENSOCKETFUNCTION)                 \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PASSWORD`

```
   (option) == CURLOPT_NOPROXY ||                                             \
   (option) == CURLOPT_PASSWORD ||                                    ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PINNEDPUBLICKEY`

```
   (option) == CURLOPT_PASSWORD ||                                            \
   (option) == CURLOPT_PINNEDPUBLICKEY ||                             ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_POSTFIELDS`

```
#define curlcheck_postfields_option(option)                                   \
  ((option) == CURLOPT_POSTFIELDS ||                                  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_POSTQUOTE`

```
   (option) == CURLOPT_MAIL_RCPT ||                                           \
   (option) == CURLOPT_POSTQUOTE ||                                   ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PREQUOTE`

```
   (option) == CURLOPT_POSTQUOTE ||                                           \
   (option) == CURLOPT_PREQUOTE ||                                    ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PREREQDATA`

```
   (option) == CURLOPT_OPENSOCKETDATA ||                                      \
   (option) == CURLOPT_PREREQDATA ||                                  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PRE_PROXY`

```
   (option) == CURLOPT_PINNEDPUBLICKEY ||                                     \
   (option) == CURLOPT_PRE_PROXY ||                                   ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROGRESSDATA`

```
   (option) == CURLOPT_PREREQDATA ||                                          \
   (option) == CURLOPT_PROGRESSDATA ||                                ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROGRESSFUNCTION`

```
              _curl_easy_setopt_err_opensocket_cb();                    \
          if((_curl_opt) == CURLOPT_PROGRESSFUNCTION)                   \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROTOCOLS_STR`

```
   (option) == CURLOPT_PRE_PROXY ||                                           \
   (option) == CURLOPT_PROTOCOLS_STR ||                               ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY`

```
   (option) == CURLOPT_PROTOCOLS_STR ||                                       \
   (option) == CURLOPT_PROXY ||                                       ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXYHEADER`

```
   (option) == CURLOPT_PREQUOTE ||                                            \
   (option) == CURLOPT_PROXYHEADER ||                                 ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXYPASSWORD`

```
   (option) == CURLOPT_PROXY_TLSAUTH_USERNAME ||                              \
   (option) == CURLOPT_PROXYPASSWORD ||                               ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXYUSERNAME`

```
   (option) == CURLOPT_PROXYPASSWORD ||                                       \
   (option) == CURLOPT_PROXYUSERNAME ||                               ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXYUSERPWD`

```
   (option) == CURLOPT_PROXYUSERNAME ||                                       \
   (option) == CURLOPT_PROXYUSERPWD ||                                ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY_CAINFO`

```
   (option) == CURLOPT_PROXY ||                                               \
   (option) == CURLOPT_PROXY_CAINFO ||                                ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY_CAPATH`

```
   (option) == CURLOPT_PROXY_CAINFO ||                                        \
   (option) == CURLOPT_PROXY_CAPATH ||                                ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY_CRLFILE`

```
   (option) == CURLOPT_PROXY_CAPATH ||                                        \
   (option) == CURLOPT_PROXY_CRLFILE ||                               ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY_ISSUERCERT`

```
   (option) == CURLOPT_PROXY_CRLFILE ||                                       \
   (option) == CURLOPT_PROXY_ISSUERCERT ||                            ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY_KEYPASSWD`

```
   (option) == CURLOPT_PROXY_ISSUERCERT ||                                    \
   (option) == CURLOPT_PROXY_KEYPASSWD ||                             ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY_PINNEDPUBLICKEY`

```
   (option) == CURLOPT_PROXY_KEYPASSWD ||                                     \
   (option) == CURLOPT_PROXY_PINNEDPUBLICKEY ||                       ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY_SERVICE_NAME`

```
   (option) == CURLOPT_PROXY_PINNEDPUBLICKEY ||                               \
   (option) == CURLOPT_PROXY_SERVICE_NAME ||                          ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY_SSLCERT`

```
   (option) == CURLOPT_PROXY_SSL_CIPHER_LIST ||                               \
   (option) == CURLOPT_PROXY_SSLCERT ||                               ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY_SSLCERTTYPE`

```
   (option) == CURLOPT_PROXY_SSLCERT ||                                       \
   (option) == CURLOPT_PROXY_SSLCERTTYPE ||                           ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY_SSLKEY`

```
   (option) == CURLOPT_PROXY_SSLCERTTYPE ||                                   \
   (option) == CURLOPT_PROXY_SSLKEY ||                                ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY_SSLKEYTYPE`

```
   (option) == CURLOPT_PROXY_SSLKEY ||                                        \
   (option) == CURLOPT_PROXY_SSLKEYTYPE ||                            ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY_SSL_CIPHER_LIST`

```
   (option) == CURLOPT_PROXY_SERVICE_NAME ||                                  \
   (option) == CURLOPT_PROXY_SSL_CIPHER_LIST ||                       ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY_TLS13_CIPHERS`

```
   (option) == CURLOPT_PROXY_SSLKEYTYPE ||                                    \
   (option) == CURLOPT_PROXY_TLS13_CIPHERS ||                         ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY_TLSAUTH_PASSWORD`

```
   (option) == CURLOPT_PROXY_TLS13_CIPHERS ||                                 \
   (option) == CURLOPT_PROXY_TLSAUTH_PASSWORD ||                      ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY_TLSAUTH_TYPE`

```
   (option) == CURLOPT_PROXY_TLSAUTH_PASSWORD ||                              \
   (option) == CURLOPT_PROXY_TLSAUTH_TYPE ||                          ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_PROXY_TLSAUTH_USERNAME`

```
   (option) == CURLOPT_PROXY_TLSAUTH_TYPE ||                                  \
   (option) == CURLOPT_PROXY_TLSAUTH_USERNAME ||                      ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_QUOTE`

```
   (option) == CURLOPT_PROXYHEADER ||                                         \
   (option) == CURLOPT_QUOTE ||                                       ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_RANDOM_FILE`

```
   (option) == CURLOPT_PROXYUSERPWD ||                                        \
   (option) == CURLOPT_RANDOM_FILE ||                                 ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_RANGE`

```
   (option) == CURLOPT_RANDOM_FILE ||                                         \
   (option) == CURLOPT_RANGE ||                                       ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_READDATA`

```
   (option) == CURLOPT_PROGRESSDATA ||                                        \
   (option) == CURLOPT_READDATA ||                                    ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_READFUNCTION`

```
              _curl_easy_setopt_err_resolver_start_callback();          \
          if((_curl_opt) == CURLOPT_READFUNCTION)                       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_REDIR_PROTOCOLS_STR`

```
   (option) == CURLOPT_RANGE ||                                               \
   (option) == CURLOPT_REDIR_PROTOCOLS_STR ||                         ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_REFERER`

```
   (option) == CURLOPT_REDIR_PROTOCOLS_STR ||                                 \
   (option) == CURLOPT_REFERER ||                                     ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_REQUEST_TARGET`

```
   (option) == CURLOPT_REFERER ||                                             \
   (option) == CURLOPT_REQUEST_TARGET ||                              ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_RESOLVE`

```
              _curl_easy_setopt_err_write_callback();                   \
          if((_curl_opt) == CURLOPT_RESOLVER_START_FUNCTION)            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_RESOLVER_START_DATA`

```
   (option) == CURLOPT_WRITEDATA ||                                           \
   (option) == CURLOPT_RESOLVER_START_DATA ||                         ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_RESOLVER_START_FUNCTION`

```
              _curl_easy_setopt_err_write_callback();                   \
          if((_curl_opt) == CURLOPT_RESOLVER_START_FUNCTION)            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_RTSP_SESSION_ID`

```
   (option) == CURLOPT_REQUEST_TARGET ||                                      \
   (option) == CURLOPT_RTSP_SESSION_ID ||                             ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_RTSP_STREAM_URI`

```
   (option) == CURLOPT_RTSP_SESSION_ID ||                                     \
   (option) == CURLOPT_RTSP_STREAM_URI ||                             ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_RTSP_TRANSPORT`

```
   (option) == CURLOPT_RTSP_STREAM_URI ||                                     \
   (option) == CURLOPT_RTSP_TRANSPORT ||                              ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SASL_AUTHZID`

```
   (option) == CURLOPT_RTSP_TRANSPORT ||                                      \
   (option) == CURLOPT_SASL_AUTHZID ||                                ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SEEKDATA`

```
   (option) == CURLOPT_READDATA ||                                            \
   (option) == CURLOPT_SEEKDATA ||                                    ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SEEKFUNCTION`

```
              _curl_easy_setopt_err_conv_cb();                          \
          if((_curl_opt) == CURLOPT_SEEKFUNCTION)                       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SERVICE_NAME`

```
   (option) == CURLOPT_SASL_AUTHZID ||                                        \
   (option) == CURLOPT_SERVICE_NAME ||                                ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SHARE`

```
              _curl_easy_setopt_err_curl_slist();                       \
          if((_curl_opt) == CURLOPT_SHARE)                              \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SOCKOPTDATA`

```
   (option) == CURLOPT_SEEKDATA ||                                            \
   (option) == CURLOPT_SOCKOPTDATA ||                                 ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SOCKOPTFUNCTION`

```
              _curl_easy_setopt_err_ioctl_cb();                         \
          if((_curl_opt) == CURLOPT_SOCKOPTFUNCTION)                    \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SOCKS5_GSSAPI_SERVICE`

```
   (option) == CURLOPT_SERVICE_NAME ||                                        \
   (option) == CURLOPT_SOCKS5_GSSAPI_SERVICE ||                       ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SOMETHING`

```
/* To add a new option to one of the groups, just add
 *   (option) == CURLOPT_SOMETHING
 * to the or-expression. If the option takes a long or curl_o...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SSH_HOSTKEYDATA`

```
   (option) == CURLOPT_TRAILERDATA ||                                         \
   (option) == CURLOPT_SSH_HOSTKEYDATA ||                             ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SSH_HOST_PUBLIC_KEY_MD5`

```
   (option) == CURLOPT_SOCKS5_GSSAPI_SERVICE ||                               \
   (option) == CURLOPT_SSH_HOST_PUBLIC_KEY_MD5 ||                     ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SSH_HOST_PUBLIC_KEY_SHA256`

```
   (option) == CURLOPT_SSH_HOST_PUBLIC_KEY_MD5 ||                             \
   (option) == CURLOPT_SSH_HOST_PUBLIC_KEY_SHA256 ||                  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SSH_KEYDATA`

```
   (option) == CURLOPT_SOCKOPTDATA ||                                         \
   (option) == CURLOPT_SSH_KEYDATA ||                                 ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SSH_KNOWNHOSTS`

```
   (option) == CURLOPT_SSH_HOST_PUBLIC_KEY_SHA256 ||                          \
   (option) == CURLOPT_SSH_KNOWNHOSTS ||                              ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SSH_PRIVATE_KEYFILE`

```
   (option) == CURLOPT_SSH_KNOWNHOSTS ||                                      \
   (option) == CURLOPT_SSH_PRIVATE_KEYFILE ||                         ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SSH_PUBLIC_KEYFILE`

```
   (option) == CURLOPT_SSH_PRIVATE_KEYFILE ||                                 \
   (option) == CURLOPT_SSH_PUBLIC_KEYFILE ||                          ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SSLCERT`

```
   (option) == CURLOPT_SSH_PUBLIC_KEYFILE ||                                  \
   (option) == CURLOPT_SSLCERT ||                                     ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SSLCERTTYPE`

```
   (option) == CURLOPT_SSLCERT ||                                             \
   (option) == CURLOPT_SSLCERTTYPE ||                                 ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SSLENGINE`

```
   (option) == CURLOPT_SSLCERTTYPE ||                                         \
   (option) == CURLOPT_SSLENGINE ||                                   ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SSLKEY`

```
   (option) == CURLOPT_SSLENGINE ||                                           \
   (option) == CURLOPT_SSLKEY ||                                      ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SSLKEYTYPE`

```
   (option) == CURLOPT_SSLKEY ||                                              \
   (option) == CURLOPT_SSLKEYTYPE ||                                  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SSL_CIPHER_LIST`

```
   (option) == CURLOPT_SSLKEYTYPE ||                                          \
   (option) == CURLOPT_SSL_CIPHER_LIST ||                             ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SSL_CTX_DATA`

```
   (option) == CURLOPT_SSH_KEYDATA ||                                         \
   (option) == CURLOPT_SSL_CTX_DATA ||                                ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SSL_CTX_FUNCTION`

```
              _curl_easy_setopt_err_debug_cb();                         \
          if((_curl_opt) == CURLOPT_SSL_CTX_FUNCTION)                   \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_SSL_EC_CURVES`

```
   (option) == CURLOPT_XOAUTH2_BEARER ||                                      \
   (option) == CURLOPT_SSL_EC_CURVES ||                               ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_STDERR`

```
              _curl_easy_setopt_err_error_buffer();                     \
          if((_curl_opt) == CURLOPT_STDERR)                             \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_TELNETOPTIONS`

```
   (option) == CURLOPT_RESOLVE ||                                             \
   (option) == CURLOPT_TELNETOPTIONS ||                               ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_TLS13_CIPHERS`

```
   (option) == CURLOPT_SSL_CIPHER_LIST ||                                     \
   (option) == CURLOPT_TLS13_CIPHERS ||                               ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_TLSAUTH_PASSWORD`

```
   (option) == CURLOPT_TLS13_CIPHERS ||                                       \
   (option) == CURLOPT_TLSAUTH_PASSWORD ||                            ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_TLSAUTH_TYPE`

```
   (option) == CURLOPT_TLSAUTH_PASSWORD ||                                    \
   (option) == CURLOPT_TLSAUTH_TYPE ||                                ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_TLSAUTH_USERNAME`

```
   (option) == CURLOPT_TLSAUTH_TYPE ||                                        \
   (option) == CURLOPT_TLSAUTH_USERNAME ||                            ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_TRAILERDATA`

```
   (option) == CURLOPT_RESOLVER_START_DATA ||                                 \
   (option) == CURLOPT_TRAILERDATA ||                                 ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_UNIX_SOCKET_PATH`

```
   (option) == CURLOPT_TLSAUTH_USERNAME ||                                    \
   (option) == CURLOPT_UNIX_SOCKET_PATH ||                            ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_URL`

```
   (option) == CURLOPT_UNIX_SOCKET_PATH ||                                    \
   (option) == CURLOPT_URL ||                                         ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_USERAGENT`

```
   (option) == CURLOPT_URL ||                                                 \
   (option) == CURLOPT_USERAGENT ||                                   ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_USERNAME`

```
   (option) == CURLOPT_USERAGENT ||                                           \
   (option) == CURLOPT_USERNAME ||                                    ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_USERPWD`

```
   (option) == CURLOPT_AWS_SIGV4 ||                                           \
   (option) == CURLOPT_USERPWD ||                                     ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_WRITEDATA`

```
   (option) == CURLOPT_SSL_CTX_DATA ||                                        \
   (option) == CURLOPT_WRITEDATA ||                                   ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_WRITEFUNCTION`

```
  ((option) == CURLOPT_HEADERFUNCTION ||                                \
   (option) == CURLOPT_WRITEFUNCTION)

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLOPT_XOAUTH2_BEARER`

```
   (option) == CURLOPT_USERPWD ||                                             \
   (option) == CURLOPT_XOAUTH2_BEARER ||                              ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLSH`

```
          if((_curl_opt) == CURLOPT_SHARE)                              \
            if(!curlcheck_ptr((value), CURLSH))                         \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLWARNING`

```
/* To define a new warning, use _CURL_WARNING(identifier, "message") */
#define CURLWARNING(id, message)                                        \
  st...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURL_ERROR_SIZE`

```
              "curl_easy_setopt expects a "
              "char buffer of CURL_ERROR_SIZE as argument for this option")
CURLWARNING(_curl_easy_setopt_...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURL_IGNORE_DEPRECATION`

```
      if(__builtin_constant_p(_curl_opt)) {                             \
        CURL_IGNORE_DEPRECATION(                                        \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLcode`

```
   curlcheck_cb_compatible((expr), _curl_ssl_ctx_callback8))
typedef CURLcode (*_curl_ssl_ctx_callback1)(CURL *, void *, void *);
typedef CURLcode (*_...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `CURLoption`

```
  __extension__({                                                       \
      CURLoption _curl_opt = (option);                                  \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `callback`

```
            if(!curlcheck_write_cb(value))                              \
              _curl_easy_setopt_err_write_callback();                   \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `called`

```
/*
 * For now, just make sure that the functions are called with three arguments
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `calling`

```

/* the actual warnings, triggered by calling the _curl_easy_setopt_err*
 * functions */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `can`

```

/* For pointers, you can use the curlcheck_ptr/curlcheck_arr macros,
 * otherwise define a new macro. Search for __builtin_types_compatible_p
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `char`

```
          if(curlcheck_string_info(_curl_info))                         \
            if(!curlcheck_arr((arg), char *))                           \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `check`

```

/* wraps curl_easy_setopt() with typechecking */

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `compiling`

```
 *       order to work around gcc bug #32061. It affects only gcc 4.3.x/4.4.x
 *       when compiling with -Wlogical-op.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `const`

```
      CURLoption _curl_opt = (option);                                  \
      if(__builtin_constant_p(_curl_opt)) {                             \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `course`

```
/* hack: if we included OpenSSL's ssl.h, we know about SSL_CTX
 * this will of course break if we are included before OpenSSL headers...
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_certinfo`

```
          if(curlcheck_certinfo_info(_curl_info))                       \
            if(!curlcheck_arr((arg), struct curl_certinfo *))           \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_conv_callback`

```
CURLWARNING(_curl_easy_setopt_err_conv_cb,
  "curl_easy_setopt expects a curl_conv_callback argument for this option")
CURLWARNING(_curl_easy_setopt_e...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_debug_callback`

```
CURLWARNING(_curl_easy_setopt_err_debug_cb,
  "curl_easy_setopt expects a curl_debug_callback argument for this option")
CURLWARNING(_curl_easy_setopt...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_easy_getinfo`

```

/* wraps curl_easy_getinfo() with typechecking */
#define curl_easy_getinfo(handle, info, arg)                            \
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_easy_setops`

```

/* groups of curl_easy_setops options that take the same type of argument */

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_easy_setopt`

```

/* wraps curl_easy_setopt() with typechecking */

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_httppost`

```
          if((_curl_opt) == CURLOPT_HTTPPOST)                           \
            if(!curlcheck_arr((value), struct curl_httppost))           \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_infotype`

```
typedef int (*_curl_debug_callback1) (CURL *,
    curl_infotype, char *, size_t, void *);
typedef int (*_curl_debug_callback2) (CURL *,
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_ioctl_callback`

```
CURLWARNING(_curl_easy_setopt_err_ioctl_cb,
  "curl_easy_setopt expects a curl_ioctl_callback argument for this option")
CURLWARNING(_curl_easy_setopt...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_mime`

```
          if((_curl_opt) == CURLOPT_MIMEPOST)                           \
            if(!curlcheck_ptr((value), curl_mime))                      \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_multi_setopt`

```
#define curl_share_setopt(share,opt,param) curl_share_setopt(share,opt,param)
#define curl_multi_setopt(handle,opt,param) curl_multi_setopt(handle,opt...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_off_t`

```
            if(!curlcheck_off_t(value))                                 \
              _curl_easy_setopt_err_curl_off_t();                       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_opensocket_callback`

```
              "curl_easy_setopt expects a "
              "curl_opensocket_callback argument for this option"
  )
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_progress_callback`

```
CURLWARNING(_curl_easy_setopt_err_progress_cb,
  "curl_easy_setopt expects a curl_progress_callback argument for this option")
CURLWARNING(_curl_easy_...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_read_callback`

```
CURLWARNING(_curl_easy_setopt_err_read_cb,
  "curl_easy_setopt expects a curl_read_callback argument for this option")
CURLWARNING(_curl_easy_setopt_e...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_resolver_start_callback`

```
              "curl_easy_setopt expects a "
              "curl_resolver_start_callback argument for this option"
  )
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_seek_callback`

```
CURLWARNING(_curl_easy_setopt_err_seek_cb,
  "curl_easy_setopt expects a curl_seek_callback argument for this option")
CURLWARNING(_curl_easy_setopt_e...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_share_setopt`

```
 */
#define curl_share_setopt(share,opt,param) curl_share_setopt(share,opt,param)
#define curl_multi_setopt(handle,opt,param) curl_multi_setopt(handle...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_slist`

```
          if(curlcheck_slist_option(_curl_opt))                         \
            if(!curlcheck_arr((value), struct curl_slist))              \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_sockaddr`

```
typedef curl_socket_t (*_curl_opensocket_callback1)
  (void *, curlsocktype, struct curl_sockaddr *);
typedef curl_socket_t (*_curl_opensocket_callbac...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_socket_t`

```
          if(curlcheck_socket_info(_curl_info))                         \
            if(!curlcheck_arr((arg), curl_socket_t))                    \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_sockopt_callback`

```
CURLWARNING(_curl_easy_setopt_err_sockopt_cb,
  "curl_easy_setopt expects a curl_sockopt_callback argument for this option")
CURLWARNING(_curl_easy_se...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_ssl_ctx_callback`

```
CURLWARNING(_curl_easy_setopt_err_ssl_ctx_cb,
  "curl_easy_setopt expects a curl_ssl_ctx_callback argument for this option")
CURLWARNING(_curl_easy_se...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_tlssessioninfo`

```
          if(curlcheck_tlssessioninfo_info(_curl_info))                 \
            if(!curlcheck_arr((arg), struct curl_tlssessioninfo *))     \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curl_write_callback`

```
CURLWARNING(_curl_easy_setopt_err_write_callback,
  "curl_easy_setopt expects a curl_write_callback argument for this option")
CURLWARNING(_curl_easy_...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_any_ptr`

```
/* XXX: should evaluate to true if expr is a pointer */
#define curlcheck_any_ptr(expr)                 \
  (sizeof(expr) == sizeof(void *))
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_arr`

```
          if((_curl_opt) == CURLOPT_HTTPPOST)                           \
            if(!curlcheck_arr((value), struct curl_httppost))           \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_cb_compatible`

```
 * function pointers, hide it */
#define curlcheck_cb_compatible(func, type)                             \
  (__builtin_types_compatible_p(__typeof__(...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_cb_data`

```
              _curl_easy_setopt_err_seek_cb();                          \
          if(curlcheck_cb_data_option(_curl_opt))                       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_cb_data_option`

```
              _curl_easy_setopt_err_seek_cb();                          \
          if(curlcheck_cb_data_option(_curl_opt))                       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_certinfo_info`

```
              _curl_easy_getinfo_err_curl_tlssesssioninfo();            \
          if(curlcheck_certinfo_info(_curl_info))                       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_conv_cb`

```
              _curl_easy_setopt_err_ssl_ctx_cb();                       \
          if(curlcheck_conv_cb_option(_curl_opt))                       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_conv_cb_option`

```
              _curl_easy_setopt_err_ssl_ctx_cb();                       \
          if(curlcheck_conv_cb_option(_curl_opt))                       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_debug_cb`

```
          if((_curl_opt) == CURLOPT_DEBUGFUNCTION)                      \
            if(!curlcheck_debug_cb(value))                              \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_double_info`

```
              _curl_easy_getinfo_err_long();                            \
          if(curlcheck_double_info(_curl_info))                         \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_error_buffer`

```
          if((_curl_opt) == CURLOPT_ERRORBUFFER)                        \
            if(!curlcheck_error_buffer(value))                          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_ioctl_cb`

```
          if((_curl_opt) == CURLOPT_IOCTLFUNCTION)                      \
            if(!curlcheck_ioctl_cb(value))                              \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_long`

```
        CURL_IGNORE_DEPRECATION(                                        \
          if(curlcheck_long_option(_curl_opt))                          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_long_info`

```
              _curl_easy_getinfo_err_string();                          \
          if(curlcheck_long_info(_curl_info))                           \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_long_option`

```
        CURL_IGNORE_DEPRECATION(                                        \
          if(curlcheck_long_option(_curl_opt))                          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_off_t`

```
              _curl_easy_setopt_err_long();                             \
          if(curlcheck_off_t_option(_curl_opt))                         \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_off_t_info`

```
              _curl_easy_getinfo_err_curl_socket();                     \
          if(curlcheck_off_t_info(_curl_info))                          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_off_t_option`

```
              _curl_easy_setopt_err_long();                             \
          if(curlcheck_off_t_option(_curl_opt))                         \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_opensocket_cb`

```
          if((_curl_opt) == CURLOPT_OPENSOCKETFUNCTION)                 \
            if(!curlcheck_opensocket_cb(value))                         \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_postfields`

```
              _curl_easy_setopt_err_FILE();                             \
          if(curlcheck_postfields_option(_curl_opt))                    \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_postfields_option`

```
              _curl_easy_setopt_err_FILE();                             \
          if(curlcheck_postfields_option(_curl_opt))                    \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_progress_cb`

```
          if((_curl_opt) == CURLOPT_PROGRESSFUNCTION)                   \
            if(!curlcheck_progress_cb(value))                           \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_ptr`

```
          if((_curl_opt) == CURLOPT_MIMEPOST)                           \
            if(!curlcheck_ptr((value), curl_mime))                      \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_read_cb`

```
          if((_curl_opt) == CURLOPT_READFUNCTION)                       \
            if(!curlcheck_read_cb(value))                               \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_resolver_start_callback`

```
          if((_curl_opt) == CURLOPT_RESOLVER_START_FUNCTION)            \
            if(!curlcheck_resolver_start_callback(value))               \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_seek_cb`

```
          if((_curl_opt) == CURLOPT_SEEKFUNCTION)                       \
            if(!curlcheck_seek_cb(value))                               \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_slist_info`

```
              _curl_easy_getinfo_err_double();                          \
          if(curlcheck_slist_info(_curl_info))                          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_slist_option`

```
              _curl_easy_setopt_err_curl_mimepost();                    \
          if(curlcheck_slist_option(_curl_opt))                         \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_socket_info`

```
              _curl_easy_getinfo_err_curl_certinfo();                   \
          if(curlcheck_socket_info(_curl_info))                         \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_sockopt_cb`

```
          if((_curl_opt) == CURLOPT_SOCKOPTFUNCTION)                    \
            if(!curlcheck_sockopt_cb(value))                            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_sometype`

```
/* To add a new kind of warning, add an
 *   if(curlcheck_sometype_option(_curl_opt))
 *     if(!curlcheck_sometype(value))
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_sometype_option`

```
/* To add a new kind of warning, add an
 *   if(curlcheck_sometype_option(_curl_opt))
 *     if(!curlcheck_sometype(value))
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_ssl_ctx_cb`

```
          if((_curl_opt) == CURLOPT_SSL_CTX_FUNCTION)                   \
            if(!curlcheck_ssl_ctx_cb(value))                            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_string`

```
              _curl_easy_setopt_err_curl_off_t();                       \
          if(curlcheck_string_option(_curl_opt))                        \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_string_info`

```
        CURL_IGNORE_DEPRECATION(                                        \
          if(curlcheck_string_info(_curl_info))                         \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_string_option`

```
              _curl_easy_setopt_err_curl_off_t();                       \
          if(curlcheck_string_option(_curl_opt))                        \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_tlssessioninfo_info`

```
              _curl_easy_getinfo_err_curl_slist();                      \
          if(curlcheck_tlssessioninfo_info(_curl_info))                 \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_write_cb`

```
              _curl_easy_setopt_err_string();                           \
          if(curlcheck_write_cb_option(_curl_opt))                      \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlcheck_write_cb_option`

```
              _curl_easy_setopt_err_string();                           \
          if(curlcheck_write_cb_option(_curl_opt))                      \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curliocmd`

```
typedef curlioerr (*_curl_ioctl_callback2)(CURL *, int, const void *);
typedef curlioerr (*_curl_ioctl_callback3)(CURL *, curliocmd, void *);
typedef ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlioerr`

```
   curlcheck_cb_compatible((expr), _curl_ioctl_callback4))
typedef curlioerr (*_curl_ioctl_callback1)(CURL *, int, void *);
typedef curlioerr (*_curl_...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `curlsocktype`

```
   curlcheck_cb_compatible((expr), _curl_sockopt_callback2))
typedef int (*_curl_sockopt_callback1)(void *, curl_socket_t, curlsocktype);
typedef int ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `data`

```
              _curl_easy_setopt_err_seek_cb();                          \
          if(curlcheck_cb_data_option(_curl_opt))                       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `define`

```
#ifndef CURLINC_TYPECHECK_GCC_H
#define CURLINC_TYPECHECK_GCC_H
/***************************************************************************
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `distinguishes`

```

/* helper: __builtin_types_compatible_p distinguishes between functions and
 * function pointers, hide it */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `double`

```
              _curl_easy_getinfo_err_long();                            \
          if(curlcheck_double_info(_curl_info))                         \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## E

### `EVALUATE`

```
 * in the GCC manual.
 * NOTE: these macros MUST NOT EVALUATE their arguments! The argument is
 * the actual expression passed to the curl_easy_setopt...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `else`

```
   curlcheck_ptr((expr), FILE))
#else /* be less strict */
#define curlcheck_cb_data(expr)                 \
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `endif`

```
  curlcheck_any_ptr(expr)
#endif

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `evaluate`

```

/* evaluates to true if option takes a long argument */
#define curlcheck_long_option(option)                   \
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `evaluates`

```

/* evaluates to true if option takes a long argument */
#define curlcheck_long_option(option)                   \
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `even`

```
/* evaluates to true if expr is of type curl_ssl_ctx_callback or "similar" */
/* this is getting even messier... */
#define curlcheck_ssl_ctx_cb(expr)...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `existing`

```
 *
 * To add an option that uses the same type as an existing option, you will
 * just need to extend the appropriate _curl_*_option macro
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `expects`

```
CURLWARNING(_curl_easy_setopt_err_long,
  "curl_easy_setopt expects a long argument for this option")
CURLWARNING(_curl_easy_setopt_err_curl_off_t,
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `expr`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `expression`

```
 *   (option) == CURLOPT_SOMETHING
 * to the or-expression. If the option takes a long or curl_off_t, you do not
 * have to do anything
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `extend`

```
 * To add an option that uses the same type as an existing option, you will
 * just need to extend the appropriate _curl_*_option macro
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## F

### `FILE`

```
          if((_curl_opt) == CURLOPT_STDERR)                             \
            if(!curlcheck_FILE(value))                                  \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `For`

```
/*
 * For now, just make sure that the functions are called with three arguments
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `for`

```
CURLWARNING(_curl_easy_setopt_err_long,
  "curl_easy_setopt expects a long argument for this option")
CURLWARNING(_curl_easy_setopt_err_curl_off_t,
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `fread`

```
  (curlcheck_NULL(expr) ||                                              \
   curlcheck_cb_compatible((expr), __typeof__(fread) *) ||              \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `func`

```
/*
 * For now, just make sure that the functions are called with three arguments
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `function`

```
/*
 * For now, just make sure that the functions are called with three arguments
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `functions`

```
/*
 * For now, just make sure that the functions are called with three arguments
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `fwrite`

```
  (curlcheck_read_cb(expr) ||                                           \
   curlcheck_cb_compatible((expr), __typeof__(fwrite) *) ||             \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## G

### `GCC`

```
#ifndef CURLINC_TYPECHECK_GCC_H
#define CURLINC_TYPECHECK_GCC_H
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `gcc`

```
 * NOTE: We use two nested 'if' statements here instead of the && operator, in
 *       order to work around gcc bug #32061. It affects only gcc 4.3.x...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `getting`

```
/* evaluates to true if expr is of type curl_ssl_ctx_callback or "similar" */
/* this is getting even messier... */
#define curlcheck_ssl_ctx_cb(expr)...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `given`

```

/* typecheck helpers -- check whether given expression has requested type */

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `groups`

```

/* groups of curl_easy_setops options that take the same type of argument */

```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## H

### `HEADER_SSL_H`

```
                                            const void *);
#ifdef HEADER_SSL_H
/* hack: if we included OpenSSL's ssl.h, we know about SSL_CTX
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `hack`

```
#ifdef HEADER_SSL_H
/* hack: if we included OpenSSL's ssl.h, we know about SSL_CTX
 * this will of course break if we are included before OpenSSL head...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `handle`

```
 */
#define curl_easy_setopt(handle, option, value)                         \
  __extension__({                                                       ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `has`

```

/* typecheck helpers -- check whether given expression has requested type */

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `headers`

```
/* hack: if we included OpenSSL's ssl.h, we know about SSL_CTX
 * this will of course break if we are included before OpenSSL headers...
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `helper`

```

/* typecheck helpers -- check whether given expression has requested type */

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `helpers`

```

/* typecheck helpers -- check whether given expression has requested type */

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `here`

```
 *
 * NOTE: We use two nested 'if' statements here instead of the && operator, in
 *       order to work around gcc bug #32061. It affects only gcc 4....
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `hide`

```
/* helper: __builtin_types_compatible_p distinguishes between functions and
 * function pointers, hide it */
#define curlcheck_cb_compatible(func, typ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `identifier`

```

/* To define a new warning, use _CURL_WARNING(identifier, "message") */
#define CURLWARNING(id, message)                                        \
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `ifdef`

```
                                            const void *);
#ifdef HEADER_SSL_H
/* hack: if we included OpenSSL's ssl.h, we know about SSL_CTX
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `ifndef`

```
#ifndef CURLINC_TYPECHECK_GCC_H
#define CURLINC_TYPECHECK_GCC_H
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `included`

```
#ifdef HEADER_SSL_H
/* hack: if we included OpenSSL's ssl.h, we know about SSL_CTX
 * this will of course break if we are included before OpenSSL head...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `info`

```

/* wraps curl_easy_getinfo() with typechecking */
#define curl_easy_getinfo(handle, info, arg)                            \
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `infos`

```

/* groups of curl_easy_getinfo infos that take the same type of argument */

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `instead`

```
 *
 * NOTE: We use two nested 'if' statements here instead of the && operator, in
 *       order to work around gcc bug #32061. It affects only gcc 4....
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `int`

```
              "curl_easy_setopt expects a "
              "private data pointer as argument for this option")
CURLWARNING(_curl_easy_setopt_err_error_...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## J

### `just`

```
 * To add an option that uses the same type as an existing option, you will
 * just need to extend the appropriate _curl_*_option macro
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `kind`

```

/* To add a new kind of warning, add an
 *   if(curlcheck_sometype_option(_curl_opt))
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `know`

```
#ifdef HEADER_SSL_H
/* hack: if we included OpenSSL's ssl.h, we know about SSL_CTX
 * this will of course break if we are included before OpenSSL head...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `length`

```
   curlcheck_cb_compatible((expr), _curl_conv_callback4))
typedef CURLcode (*_curl_conv_callback1)(char *, size_t length);
typedef CURLcode (*_curl_co...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `less`

```
   curlcheck_ptr((expr), FILE))
#else /* be less strict */
#define curlcheck_cb_data(expr)                 \
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `long`

```
        CURL_IGNORE_DEPRECATION(                                        \
          if(curlcheck_long_option(_curl_opt))                          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## M

### `MUST`

```
 * in the GCC manual.
 * NOTE: these macros MUST NOT EVALUATE their arguments! The argument is
 * the actual expression passed to the curl_easy_setopt...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `macro`

```
 * To add an option that uses the same type as an existing option, you will
 * just need to extend the appropriate _curl_*_option macro
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `macros`

```

/* For pointers, you can use the curlcheck_ptr/curlcheck_arr macros,
 * otherwise define a new macro. Search for __builtin_types_compatible_p
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `make`

```
/*
 * For now, just make sure that the functions are called with three arguments
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `manual`

```
 * otherwise define a new macro. Search for __builtin_types_compatible_p
 * in the GCC manual.
 * NOTE: these macros MUST NOT EVALUATE their arguments...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `matter`

```

/* evaluates to true if expr is a long (no matter the signedness)
 * XXX: for now, int is also accepted (and therefore short and char, which
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `means`

```
 * the actual expression passed to the curl_easy_setopt macro. This
 * means that you can only apply the sizeof and __typeof__ operators, no
 * == or ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `message`

```

/* To define a new warning, use _CURL_WARNING(identifier, "message") */
#define CURLWARNING(id, message)                                        \
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `messier`

```
/* evaluates to true if expr is of type curl_ssl_ctx_callback or "similar" */
/* this is getting even messier... */
#define curlcheck_ssl_ctx_cb(expr)...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `must`

```
/* evaluates to true if expr is NULL */
/* XXX: must not evaluate expr, so this check is not accurate */
#define curlcheck_NULL(expr)                 ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## N

### `NOT`

```
 *
 * NOTE: We use two nested 'if' statements here instead of the && operator, in
 *       order to work around gcc bug #32061. It affects only gcc 4....
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `NOTE`

```
 *
 * NOTE: We use two nested 'if' statements here instead of the && operator, in
 *       order to work around gcc bug #32061. It affects only gcc 4....
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `NULL`

```

/* evaluates to true if expr is NULL */
/* XXX: must not evaluate expr, so this check is not accurate */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `need`

```
 * To add an option that uses the same type as an existing option, you will
 * just need to extend the appropriate _curl_*_option macro
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `nested`

```
 *
 * NOTE: We use two nested 'if' statements here instead of the && operator, in
 *       order to work around gcc bug #32061. It affects only gcc 4....
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `new`

```

/* To add a new kind of warning, add an
 *   if(curlcheck_sometype_option(_curl_opt))
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `not`

```
 *   (option) == CURLOPT_SOMETHING
 * to the or-expression. If the option takes a long or curl_off_t, you do not
 * have to do anything
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `now`

```
/*
 * For now, just make sure that the functions are called with three arguments
 */
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## O

### `OpenSSL`

```
#ifdef HEADER_SSL_H
/* hack: if we included OpenSSL's ssl.h, we know about SSL_CTX
 * this will of course break if we are included before OpenSSL head...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `one`

```

/* To add a new option to one of the groups, just add
 *   (option) == CURLOPT_SOMETHING
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `only`

```
 * NOTE: We use two nested 'if' statements here instead of the && operator, in
 *       order to work around gcc bug #32061. It affects only gcc 4.3.x...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `operator`

```
 *
 * NOTE: We use two nested 'if' statements here instead of the && operator, in
 *       order to work around gcc bug #32061. It affects only gcc 4....
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `operators`

```
 * the actual expression passed to the curl_easy_setopt macro. This
 * means that you can only apply the sizeof and __typeof__ operators, no
 * == or ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `option`

```
/* To add a new kind of warning, add an
 *   if(curlcheck_sometype_option(_curl_opt))
 *     if(!curlcheck_sometype(value))
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `options`

```

/* groups of curl_easy_setops options that take the same type of argument */

```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `order`

```
 * NOTE: We use two nested 'if' statements here instead of the && operator, in
 *       order to work around gcc bug #32061. It affects only gcc 4.3.x...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `otherwise`

```
/* For pointers, you can use the curlcheck_ptr/curlcheck_arr macros,
 * otherwise define a new macro. Search for __builtin_types_compatible_p
 * in th...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## P

### `POST`

```
              _curl_easy_setopt_err_postfields();                       \
          if((_curl_opt) == CURLOPT_HTTPPOST)                           \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `param`

```
 */
#define curl_share_setopt(share,opt,param) curl_share_setopt(share,opt,param)
#define curl_multi_setopt(handle,opt,param) curl_multi_setopt(handle...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `pass`

```

/* evaluates to true if option takes a data argument to pass to a callback */
#define curlcheck_cb_data_option(option)                               ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `passed`

```
 * NOTE: these macros MUST NOT EVALUATE their arguments! The argument is
 * the actual expression passed to the curl_easy_setopt macro. This
 * means ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `pointer`

```
              "curl_easy_setopt expects a "
              "private data pointer as argument for this option")
CURLWARNING(_curl_easy_setopt_err_error_...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `pointers`

```

/* For pointers, you can use the curlcheck_ptr/curlcheck_arr macros,
 * otherwise define a new macro. Search for __builtin_types_compatible_p
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `private`

```
              "curl_easy_setopt expects a "
              "private data pointer as argument for this option")
CURLWARNING(_curl_easy_setopt_err_error_...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `promoted`

```
 * XXX: for now, int is also accepted (and therefore short and char, which
 * are promoted to int when passed to a variadic function) */
#define curlc...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `requested`

```

/* typecheck helpers -- check whether given expression has requested type */

```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `SSL_CTX`

```
              _curl_easy_setopt_err_debug_cb();                         \
          if((_curl_opt) == CURLOPT_SSL_CTX_FUNCTION)                   \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `Search`

```
/* For pointers, you can use the curlcheck_ptr/curlcheck_arr macros,
 * otherwise define a new macro. Search for __builtin_types_compatible_p
 * in th...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `same`

```
 *
 * To add an option that uses the same type as an existing option, you will
 * just need to extend the appropriate _curl_*_option macro
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `share`

```
 */
#define curl_share_setopt(share,opt,param) curl_share_setopt(share,opt,param)
#define curl_multi_setopt(handle,opt,param) curl_multi_setopt(handle...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `short`

```
/* evaluates to true if expr is a long (no matter the signedness)
 * XXX: for now, int is also accepted (and therefore short and char, which
 * are pr...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `signed`

```
  (curlcheck_arr((expr), char) ||                                       \
   curlcheck_arr((expr), signed char) ||                                \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `signedness`

```

/* evaluates to true if expr is a long (no matter the signedness)
 * XXX: for now, int is also accepted (and therefore short and char, which
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `similar`

```

/* evaluates to true if expr is of type curl_read_callback or "similar" */
#define curlcheck_read_cb(expr)                                         \
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `size`

```
 * the actual expression passed to the curl_easy_setopt macro. This
 * means that you can only apply the sizeof and __typeof__ operators, no
 * == or ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `size_t`

```
   curlcheck_cb_compatible((expr), _curl_read_callback6))
typedef size_t (*_curl_read_callback1)(char *, size_t, size_t, void *);
typedef size_t (*_cu...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `sizeof`

```
 * the actual expression passed to the curl_easy_setopt macro. This
 * means that you can only apply the sizeof and __typeof__ operators, no
 * == or ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `ssl`

```
          if((_curl_opt) == CURLOPT_SSL_CTX_FUNCTION)                   \
            if(!curlcheck_ssl_ctx_cb(value))                            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `Wlogical`

```
 *       order to work around gcc bug #32061. It affects only gcc 4.3.x/4.4.x
 *       when compiling with -Wlogical-op.
 *
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## X

### `XXX`

```

/* XXX: should evaluate to true if expr is a pointer */
#define curlcheck_any_ptr(expr)                 \
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


## _

### `_curl_`

```
/* To add a new kind of warning, add an
 *   if(curlcheck_sometype_option(_curl_opt))
 *     if(!curlcheck_sometype(value))
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_conv_callback1`

```
   curlcheck_cb_compatible((expr), curl_conv_callback) ||               \
   curlcheck_cb_compatible((expr), _curl_conv_callback1) ||             \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_conv_callback2`

```
   curlcheck_cb_compatible((expr), _curl_conv_callback1) ||             \
   curlcheck_cb_compatible((expr), _curl_conv_callback2) ||             \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_conv_callback3`

```
   curlcheck_cb_compatible((expr), _curl_conv_callback2) ||             \
   curlcheck_cb_compatible((expr), _curl_conv_callback3) ||             \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_conv_callback4`

```
   curlcheck_cb_compatible((expr), _curl_conv_callback3) ||             \
   curlcheck_cb_compatible((expr), _curl_conv_callback4))
typedef CURLcode (...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_debug_callback1`

```
   curlcheck_cb_compatible((expr), curl_debug_callback) ||              \
   curlcheck_cb_compatible((expr), _curl_debug_callback1) ||            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_debug_callback2`

```
   curlcheck_cb_compatible((expr), _curl_debug_callback1) ||            \
   curlcheck_cb_compatible((expr), _curl_debug_callback2) ||            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_debug_callback3`

```
   curlcheck_cb_compatible((expr), _curl_debug_callback2) ||            \
   curlcheck_cb_compatible((expr), _curl_debug_callback3) ||            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_debug_callback4`

```
   curlcheck_cb_compatible((expr), _curl_debug_callback3) ||            \
   curlcheck_cb_compatible((expr), _curl_debug_callback4) ||            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_debug_callback5`

```
   curlcheck_cb_compatible((expr), _curl_debug_callback4) ||            \
   curlcheck_cb_compatible((expr), _curl_debug_callback5) ||            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_debug_callback6`

```
   curlcheck_cb_compatible((expr), _curl_debug_callback5) ||            \
   curlcheck_cb_compatible((expr), _curl_debug_callback6) ||            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_debug_callback7`

```
   curlcheck_cb_compatible((expr), _curl_debug_callback6) ||            \
   curlcheck_cb_compatible((expr), _curl_debug_callback7) ||            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_debug_callback8`

```
   curlcheck_cb_compatible((expr), _curl_debug_callback7) ||            \
   curlcheck_cb_compatible((expr), _curl_debug_callback8))
typedef int (*_cu...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_getinfo_err_curl_certinfo`

```
            if(!curlcheck_arr((arg), struct curl_certinfo *))           \
              _curl_easy_getinfo_err_curl_certinfo();                   \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_getinfo_err_curl_off_t`

```
            if(!curlcheck_arr((arg), curl_off_t))                       \
              _curl_easy_getinfo_err_curl_off_t();                      \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_getinfo_err_curl_slist`

```
            if(!curlcheck_arr((arg), struct curl_slist *))              \
              _curl_easy_getinfo_err_curl_slist();                      \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_getinfo_err_curl_socket`

```
            if(!curlcheck_arr((arg), curl_socket_t))                    \
              _curl_easy_getinfo_err_curl_socket();                     \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_getinfo_err_curl_tlssesssioninfo`

```
            if(!curlcheck_arr((arg), struct curl_tlssessioninfo *))     \
              _curl_easy_getinfo_err_curl_tlssesssioninfo();            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_getinfo_err_double`

```
            if(!curlcheck_arr((arg), double))                           \
              _curl_easy_getinfo_err_double();                          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_getinfo_err_long`

```
            if(!curlcheck_arr((arg), long))                             \
              _curl_easy_getinfo_err_long();                            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_getinfo_err_string`

```
            if(!curlcheck_arr((arg), char *))                           \
              _curl_easy_getinfo_err_string();                          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err`

```
 *     if(!curlcheck_sometype(value))
 *       _curl_easy_setopt_err_sometype();
 * block and define curlcheck_sometype_option, curlcheck_sometype and
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_cb_data`

```
            if(!curlcheck_cb_data(value))                               \
              _curl_easy_setopt_err_cb_data();                          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_conv_cb`

```
            if(!curlcheck_conv_cb(value))                               \
              _curl_easy_setopt_err_conv_cb();                          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_curl_httpost`

```
            if(!curlcheck_arr((value), struct curl_httppost))           \
              _curl_easy_setopt_err_curl_httpost();                     \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_curl_mimepost`

```
            if(!curlcheck_ptr((value), curl_mime))                      \
              _curl_easy_setopt_err_curl_mimepost();                    \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_curl_off_t`

```
            if(!curlcheck_off_t(value))                                 \
              _curl_easy_setopt_err_curl_off_t();                       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_curl_slist`

```
            if(!curlcheck_arr((value), struct curl_slist))              \
              _curl_easy_setopt_err_curl_slist();                       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_debug_cb`

```
            if(!curlcheck_debug_cb(value))                              \
              _curl_easy_setopt_err_debug_cb();                         \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_error_buffer`

```
            if(!curlcheck_error_buffer(value))                          \
              _curl_easy_setopt_err_error_buffer();                     \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_ioctl_cb`

```
            if(!curlcheck_ioctl_cb(value))                              \
              _curl_easy_setopt_err_ioctl_cb();                         \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_long`

```
            if(!curlcheck_long(value))                                  \
              _curl_easy_setopt_err_long();                             \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_opensocket_cb`

```
            if(!curlcheck_opensocket_cb(value))                         \
              _curl_easy_setopt_err_opensocket_cb();                    \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_postfields`

```
            if(!curlcheck_postfields(value))                            \
              _curl_easy_setopt_err_postfields();                       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_progress_cb`

```
            if(!curlcheck_progress_cb(value))                           \
              _curl_easy_setopt_err_progress_cb();                      \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_read_cb`

```
            if(!curlcheck_read_cb(value))                               \
              _curl_easy_setopt_err_read_cb();                          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_resolver_start_callback`

```
            if(!curlcheck_resolver_start_callback(value))               \
              _curl_easy_setopt_err_resolver_start_callback();          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_seek_cb`

```
            if(!curlcheck_seek_cb(value))                               \
              _curl_easy_setopt_err_seek_cb();                          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_sockopt_cb`

```
            if(!curlcheck_sockopt_cb(value))                            \
              _curl_easy_setopt_err_sockopt_cb();                       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_sometype`

```
 *     if(!curlcheck_sometype(value))
 *       _curl_easy_setopt_err_sometype();
 * block and define curlcheck_sometype_option, curlcheck_sometype and
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_ssl_ctx_cb`

```
            if(!curlcheck_ssl_ctx_cb(value))                            \
              _curl_easy_setopt_err_ssl_ctx_cb();                       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_string`

```
            if(!curlcheck_string(value))                                \
              _curl_easy_setopt_err_string();                           \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_easy_setopt_err_write_callback`

```
            if(!curlcheck_write_cb(value))                              \
              _curl_easy_setopt_err_write_callback();                   \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_info`

```
  __extension__({                                                       \
      CURLINFO _curl_info = (info);                                     \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_ioctl_callback1`

```
   curlcheck_cb_compatible((expr), curl_ioctl_callback) ||              \
   curlcheck_cb_compatible((expr), _curl_ioctl_callback1) ||            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_ioctl_callback2`

```
   curlcheck_cb_compatible((expr), _curl_ioctl_callback1) ||            \
   curlcheck_cb_compatible((expr), _curl_ioctl_callback2) ||            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_ioctl_callback3`

```
   curlcheck_cb_compatible((expr), _curl_ioctl_callback2) ||            \
   curlcheck_cb_compatible((expr), _curl_ioctl_callback3) ||            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_ioctl_callback4`

```
   curlcheck_cb_compatible((expr), _curl_ioctl_callback3) ||            \
   curlcheck_cb_compatible((expr), _curl_ioctl_callback4))
typedef curlioerr...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_opensocket_callback1`

```
   curlcheck_cb_compatible((expr), curl_opensocket_callback) ||         \
   curlcheck_cb_compatible((expr), _curl_opensocket_callback1) ||       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_opensocket_callback2`

```
   curlcheck_cb_compatible((expr), _curl_opensocket_callback1) ||       \
   curlcheck_cb_compatible((expr), _curl_opensocket_callback2) ||       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_opensocket_callback3`

```
   curlcheck_cb_compatible((expr), _curl_opensocket_callback2) ||       \
   curlcheck_cb_compatible((expr), _curl_opensocket_callback3) ||       \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_opensocket_callback4`

```
   curlcheck_cb_compatible((expr), _curl_opensocket_callback3) ||       \
   curlcheck_cb_compatible((expr), _curl_opensocket_callback4))
typedef curl...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_opt`

```
/* To add a new kind of warning, add an
 *   if(curlcheck_sometype_option(_curl_opt))
 *     if(!curlcheck_sometype(value))
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_progress_callback1`

```
   curlcheck_cb_compatible((expr), curl_progress_callback) ||           \
   curlcheck_cb_compatible((expr), _curl_progress_callback1) ||         \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_progress_callback2`

```
   curlcheck_cb_compatible((expr), _curl_progress_callback1) ||         \
   curlcheck_cb_compatible((expr), _curl_progress_callback2))
typedef int (*...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_read_callback1`

```
   curlcheck_cb_compatible((expr), curl_read_callback) ||               \
   curlcheck_cb_compatible((expr), _curl_read_callback1) ||             \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_read_callback2`

```
   curlcheck_cb_compatible((expr), _curl_read_callback1) ||             \
   curlcheck_cb_compatible((expr), _curl_read_callback2) ||             \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_read_callback3`

```
   curlcheck_cb_compatible((expr), _curl_read_callback2) ||             \
   curlcheck_cb_compatible((expr), _curl_read_callback3) ||             \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_read_callback4`

```
   curlcheck_cb_compatible((expr), _curl_read_callback3) ||             \
   curlcheck_cb_compatible((expr), _curl_read_callback4) ||             \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_read_callback5`

```
   curlcheck_cb_compatible((expr), _curl_read_callback4) ||             \
   curlcheck_cb_compatible((expr), _curl_read_callback5) ||             \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_read_callback6`

```
   curlcheck_cb_compatible((expr), _curl_read_callback5) ||             \
   curlcheck_cb_compatible((expr), _curl_read_callback6))
typedef size_t (*_...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_seek_callback1`

```
   curlcheck_cb_compatible((expr), curl_seek_callback) ||               \
   curlcheck_cb_compatible((expr), _curl_seek_callback1) ||             \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_seek_callback2`

```
   curlcheck_cb_compatible((expr), _curl_seek_callback1) ||             \
   curlcheck_cb_compatible((expr), _curl_seek_callback2))
typedef CURLcode (...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_sockopt_callback1`

```
   curlcheck_cb_compatible((expr), curl_sockopt_callback) ||            \
   curlcheck_cb_compatible((expr), _curl_sockopt_callback1) ||          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_sockopt_callback2`

```
   curlcheck_cb_compatible((expr), _curl_sockopt_callback1) ||          \
   curlcheck_cb_compatible((expr), _curl_sockopt_callback2))
typedef int (*_...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_ssl_ctx_callback1`

```
   curlcheck_cb_compatible((expr), curl_ssl_ctx_callback) ||            \
   curlcheck_cb_compatible((expr), _curl_ssl_ctx_callback1) ||          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_ssl_ctx_callback2`

```
   curlcheck_cb_compatible((expr), _curl_ssl_ctx_callback1) ||          \
   curlcheck_cb_compatible((expr), _curl_ssl_ctx_callback2) ||          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_ssl_ctx_callback3`

```
   curlcheck_cb_compatible((expr), _curl_ssl_ctx_callback2) ||          \
   curlcheck_cb_compatible((expr), _curl_ssl_ctx_callback3) ||          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_ssl_ctx_callback4`

```
   curlcheck_cb_compatible((expr), _curl_ssl_ctx_callback3) ||          \
   curlcheck_cb_compatible((expr), _curl_ssl_ctx_callback4) ||          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_ssl_ctx_callback5`

```
   curlcheck_cb_compatible((expr), _curl_ssl_ctx_callback4) ||          \
   curlcheck_cb_compatible((expr), _curl_ssl_ctx_callback5) ||          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_ssl_ctx_callback6`

```
   curlcheck_cb_compatible((expr), _curl_ssl_ctx_callback5) ||          \
   curlcheck_cb_compatible((expr), _curl_ssl_ctx_callback6) ||          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_ssl_ctx_callback7`

```
   curlcheck_cb_compatible((expr), _curl_ssl_ctx_callback6) ||          \
   curlcheck_cb_compatible((expr), _curl_ssl_ctx_callback7) ||          \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_ssl_ctx_callback8`

```
   curlcheck_cb_compatible((expr), _curl_ssl_ctx_callback7) ||          \
   curlcheck_cb_compatible((expr), _curl_ssl_ctx_callback8))
typedef CURLcod...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_write_callback1`

```
   curlcheck_cb_compatible((expr), curl_write_callback) ||              \
   curlcheck_cb_compatible((expr), _curl_write_callback1) ||            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_write_callback2`

```
   curlcheck_cb_compatible((expr), _curl_write_callback1) ||            \
   curlcheck_cb_compatible((expr), _curl_write_callback2) ||            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_write_callback3`

```
   curlcheck_cb_compatible((expr), _curl_write_callback2) ||            \
   curlcheck_cb_compatible((expr), _curl_write_callback3) ||            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_write_callback4`

```
   curlcheck_cb_compatible((expr), _curl_write_callback3) ||            \
   curlcheck_cb_compatible((expr), _curl_write_callback4) ||            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_write_callback5`

```
   curlcheck_cb_compatible((expr), _curl_write_callback4) ||            \
   curlcheck_cb_compatible((expr), _curl_write_callback5) ||            \
  ...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_curl_write_callback6`

```
   curlcheck_cb_compatible((expr), _curl_write_callback5) ||            \
   curlcheck_cb_compatible((expr), _curl_write_callback6))
typedef size_t (*...
```

[↑ Back to docs](typecheck-gcc_h_docs.md)

### `_option`

```
/* To add a new kind of warning, add an
 *   if(curlcheck_sometype_option(_curl_opt))
 *     if(!curlcheck_sometype(value))
```

[↑ Back to docs](typecheck-gcc_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
